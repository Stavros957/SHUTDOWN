# SHUTDOWN.COM

Standalone 16-bit DOS utility (Silent Edition) by **Stavros957 (2026)** for powering off or rebooting x86 PCs from Real Mode or Virtual 8086 (V86) Mode (such as under EMM386).

In the silent edition (`shutdown.asm`), pre-power-off ACPI diagnostic output is removed, while error messages, usage text, and the reboot notice remain intact.

## Building

Requires **NASM** (Netwide Assembler):

```bat
nasm -f bin shutdown.asm -o shutdown.com
```

Produces a flat DOS `.COM` executable (`org 100h`, 16-bit).

## How It Works

- **Power off:** Tries APM BIOS first, then falls through to ACPI S5 (Soft Off) with table discovery and `_S5_` parsing in both Real Mode and V86 Mode.
- **Reboot:** Prints `Rebooting...` and tries ACPI `RESET_REG` (Real Mode only), PCI Reset Control Register (`0CF9h`), the 8042 keyboard controller (`64h`), and the BIOS Warm Reset Vector in order.

## Exit Codes

- `0`: Usage screen displayed.
- `1`: Power-off failed with an error message.

## Limitations

- Physical addresses above 4 GB are skipped.
- Only System I/O address space is used for extended ACPI register blocks.
- In V86 Mode, RSDT, XSDT, and FACP tables larger than 4096 bytes are rejected, and reboot skips ACPI `RESET_REG`.
