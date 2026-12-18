# QEMU Emulation

HexDrive launches QEMU for generic CPU emulation after firmware decryption and
architecture identification.

## Supported architecture choices

- ARM
- AArch64
- x86_64
- MIPS
- MIPSEL
- RISC-V 64-bit

## Emulator settings

- Architecture
- Machine name
- Memory size
- Optional kernel image
- Optional kernel arguments

## Launch workflow

1. Choose a decrypted firmware, raw filesystem, or bootable image.
2. Select the architecture.
3. Use the default machine or enter the correct machine name.
4. Add a kernel image and arguments when required.
5. Select **Emulate image**.

QEMU logs are written beside the selected image with a `.qemu.log` suffix.

## Hardware limitation

QEMU does not automatically reproduce vehicle CAN buses, infotainment
peripherals, secure elements, vehicle-specific device trees, or proprietary
hardware. Those components require a separate hardware model.
