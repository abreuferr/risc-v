#: Title       : NetBird em RISC-V
#: Author      : "Caio Abreu Ferreira" <abreuferr_gmail.com>
#: Description : compilar e instalar o NetBird em RISC-V, testando na VM
#:                debian13-riscv64 antes de portar para a Milk-V Duo S
#: Options     : None
#: Reference   : https://netbird.io/

# Objetivo

Instalar o [NetBird](https://netbird.io/) (mesh VPN baseado em WireGuard)
em RISC-V. A VM `debian13-riscv64` (ver [qemu.md](qemu.md)) é o ambiente de
teste antes de portar para hardware real, a placa Milk-V Duo S.

# Binário oficial não existe para riscv64

A release do NetBird (`netbirdio/netbird` no GitHub) não publica tarball
para `riscv64` — só `amd64`, `arm64`, `armv6`, `386` e variantes `mips`.
Confirmado checando os assets da release `v0.78.1` via API do GitHub.

Por isso, é necessário compilar a partir do código-fonte com `GOARCH=riscv64`.

# Compilação: cross-compile no host x86_64 (recomendado)

Build nativo na VM riscv64 (2 vCPU, QEMU/TCG) levou **~24 minutos** — cada
instrução do compilador Go roda emulada. Cross-compilar no host `x86_64` é
muito mais rápido (~1m40s) porque o Go faz cross-compilation nativamente,
sem CGO e sem emulação:

```bash
sudo apt-get install -y golang-go git
git clone https://github.com/netbirdio/netbird.git
cd netbird
GOOS=linux GOARCH=riscv64 CGO_ENABLED=0 go build -o netbird-riscv64 ./client
```

Depois, copiar o binário para a VM (ou para a Milk-V Duo S) por `scp`:

```bash
scp netbird-riscv64 cferreira@<ip-da-vm>:~/netbird
```

Sobre a versão do `golang-go` do apt (Debian trixie: `2:1.24~2`) parecer
antiga: não é um problema. O `go.mod` do NetBird fixa
`toolchain go1.26.7`, e o Go usa `GOTOOLCHAIN=auto` (padrão) — baixa e usa
automaticamente a versão exigida pelo projeto, mesmo partindo de um Go mais
antigo. O binário final é compilado com a toolchain pinada (confirmado com
`go version -m netbird-riscv64`), não com a versão do pacote. Instalar o Go
do site oficial só seria necessário para fixar a versão manualmente ou sem
acesso à internet para o download automático do toolchain.

# Compilação nativa na VM (alternativa, mais lenta)

```bash
sudo apt-get install -y golang-go git build-essential
git clone https://github.com/netbirdio/netbird.git
cd netbird
go build -o netbird ./client
```

# Instalar e conectar (SSO)

Instalar como serviço systemd e iniciar:

```bash
sudo ./netbird service install
sudo ./netbird service start
```

Conectar via login SSO interativo (mostra uma URL de ativação — abrir num
navegador e autorizar):

```bash
./netbird up
```

Se a autorização não completar a tempo (código expira), matar o processo
e rodar `./netbird up` de novo para gerar uma URL nova.

# Status (2026-09-09)

NetBird rodando como serviço systemd na VM `debian13-riscv64`, conectado
via SSO ao NetBird Cloud. Peer visível no dashboard, IP mesh
`100.106.222.46/10`, interface WireGuard tipo `Kernel`, Management/Signal
conectados, 4/4 relays disponíveis. Etapa intermediária (VM) concluída —
falta portar para a Milk-V Duo S real.

```
$ netbird status
OS: linux/riscv64
Management: Connected
Signal: Connected
NetBird IP: 100.106.222.46/10
Interface type: Kernel
```
