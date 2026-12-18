# HexDrive Wiki

HexDrive is a cross-platform tool for inspecting, extracting, decrypting, and emulating automotive firmware update files.

## Documentation

- [Getting Started](Getting-Started)
- [Supported Formats](Supported-Formats)
- [Decryption](Decryption)
- [QEMU Emulation](QEMU-Emulation)
- [Building from Source](Building-from-Source)
- [Limitations and Safety](Limitations-and-Safety)

## Downloads

- [Latest release](https://github.com/santinozunino/HexDrive/releases/latest)
- [Source code](https://github.com/santinozunino/HexDrive)

## Quick start

1. Download the Linux or Windows executable from the latest release.
2. Open HexDrive.
3. Choose a firmware/update file.
4. Use **Extract update** for standard containers or **Scan embedded** for raw binaries.
5. Use the format-specific actions when the file is an RPCU/Mazda package.

> Proprietary encrypted firmware requires an authorized key and a format-specific parser. HexDrive never guesses or fabricates keys.