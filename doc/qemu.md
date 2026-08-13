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
```bash
wget https://cdimage.debian.org/cdimage/cloud/trixie/latest/debian-13-nocloud-riscv64.qcow2
```
