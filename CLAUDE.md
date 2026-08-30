# Convenções do projeto risc-v

Ver README.md para o setup. Aqui só o que não é óbvio.

- Emulação via QEMU/TCG, não KVM — host `x86_64` e guest `riscv64` têm
  arquiteturas diferentes; KVM exige mesma arquitetura entre host e guest.
- `src/` ainda vazio (só `.gitkeep`) — nenhum código produzido até agora.
