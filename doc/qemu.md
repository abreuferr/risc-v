#: Title : risc-v e qemu
#: Author : "Caio Abreu Ferreira" <abreuferr_gmail.com>
#: Description : como criar uma vm Debian RISC-V em um servidor x86_64 via QEMU
#: Options : None
#: Reference :


# Debian RISC-V em host x86_64

Este projeto documenta a criação de uma máquina virtual Debian `riscv64`
em um servidor `x86_64`.

Como a arquitetura do sistema convidado é diferente da arquitetura do host,
a VM é executada por emulação com o QEMU/TCG. O KVM não pode ser usado para
acelerar esse cenário, pois ele exige que host e convidado usem a mesma
arquitetura de CPU.

# Download da imagem

A variante `nocloud` não tem cloud-init, então não dá para provisionar
usuário e chave SSH sem console manual. Por isso, usamos a variante
`generic`, que tem cloud-init.

```bash
wget https://cdimage.debian.org/cdimage/cloud/trixie/latest/debian-13-generic-riscv64.qcow2
sha512sum -c <(curl -s https://cdimage.debian.org/cdimage/cloud/trixie/latest/SHA512SUMS | grep generic-riscv64.qcow2)
```

# Dependências no host

```bash
sudo apt-get install qemu-system-misc u-boot-qemu
```

- `qemu-system-misc`: fornece o `qemu-system-riscv64`.
- `u-boot-qemu`: fornece o U-Boot usado para inicializar a máquina `virt`
  riscv64. O QEMU já carrega o OpenSBI (firmware S-mode) por padrão; o
  U-Boot é o próximo estágio, que lê o disco e inicia o GRUB/kernel do
  convidado. Não há descritor de firmware riscv64 em
  `/usr/share/qemu/firmware/` (só existe para x86_64/edk2), então o
  autodetect de firmware do `virt-install` não funciona aqui — o boot é
  feito passando o binário do U-Boot diretamente como kernel (equivalente
  ao `-kernel` do QEMU), sem usar pflash/NVRAM.

# Disco da VM

Disco em `/data/images` (convenção do host, nunca em
`/var/lib/libvirt/images`), redimensionado para 20G:

```bash
sudo cp debian-13-generic-riscv64.qcow2 /data/images/debian13-riscv64.qcow2
sudo qemu-img resize /data/images/debian13-riscv64.qcow2 20G
sudo chown root:root /data/images/debian13-riscv64.qcow2
sudo chmod 600 /data/images/debian13-riscv64.qcow2
```

Observação: a raiz da imagem cloud oficial do Debian riscv64 é ext4. Não há
suporte oficial para converter para Btrfs via cloud-init no primeiro boot
(exigiria reparticionar/reformatar em tempo de boot), então esta VM foge da
convenção padrão de raiz Btrfs.

# Provisionamento com cloud-init

Usuário `cferreira` com a chave `~/.ssh/pessoal_ec1.pub`, login só por
chave (sem senha), sudo sem senha:

`user-data`:
```yaml
#cloud-config
hostname: debian13-riscv64
users:
  - name: cferreira
    groups: sudo
    shell: /bin/bash
    sudo: 'ALL=(ALL) NOPASSWD:ALL'
    ssh_authorized_keys:
      - ecdsa-sha2-nistp384 AAAA... pessoal_ec1
ssh_pwauth: false
disable_root: true
package_update: true
growpart:
  mode: auto
  devices: ['/']
resize_rootfs: true
```

`meta-data`:
```yaml
instance-id: debian13-riscv64
local-hostname: debian13-riscv64
```

Gerar o ISO `cidata` (não há `cloud-localds` no host, usamos `xorriso`):

```bash
xorriso -as genisoimage -output cidata.iso -volid CIDATA -joliet -rock user-data meta-data
sudo cp cidata.iso /data/images/debian13-riscv64-cidata.iso
sudo chown root:root /data/images/debian13-riscv64-cidata.iso
sudo chmod 640 /data/images/debian13-riscv64-cidata.iso
```

# Rede

A rede NAT padrão do libvirt (`default`, `192.168.122.0/24`) já é usada
pelas outras VMs do host em `qemu:///system`. Se não existir/estiver
inativa:

```bash
virsh -c qemu:///system net-start default
virsh -c qemu:///system net-autostart default
```

# Criação da VM

```bash
virt-install \
  --connect qemu:///system \
  --name debian13-riscv64 \
  --osinfo debian13 \
  --arch riscv64 \
  --machine virt \
  --virt-type qemu \
  --memory 2048 \
  --vcpus 2 \
  --cpu rv64 \
  --disk path=/data/images/debian13-riscv64.qcow2,bus=virtio,format=qcow2 \
  --disk path=/data/images/debian13-riscv64-cidata.iso,device=cdrom,bus=scsi \
  --network network=default,model=virtio \
  --boot kernel=/usr/lib/u-boot/qemu-riscv64_smode/u-boot.bin \
  --graphics none \
  --console pty,target_type=serial \
  --import \
  --noautoconsole
```

Depois do primeiro boot (cloud-init aplica o usuário e redimensiona a
partição raiz), acompanhar o IP e acessar por SSH:

```bash
virsh -c qemu:///system net-dhcp-leases default
ssh cferreira@<ip-da-vm>
```

O CD-ROM de cloud-init pode ser removido do domínio depois do primeiro boot
(`virsh -c qemu:///system detach-disk debian13-riscv64 sda --config`), já
que só é necessário na primeira inicialização.

# VM criada

- Nome do domínio: `debian13-riscv64` (`virsh -c qemu:///system list --all`).
- Autostart habilitado (`virsh -c qemu:///system autostart debian13-riscv64`).
- IP via DHCP na rede `default` — consultar com
  `virsh -c qemu:///system net-dhcp-leases default`.
- Gerenciamento: `virsh -c qemu:///system {start,shutdown,console,dominfo} debian13-riscv64`.
