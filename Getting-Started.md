# Getting Started

## Download

Download the latest Linux or Windows executable from the
[HexDrive releases page](https://github.com/santinozunino/HexDrive/releases).

## Run

### Linux

Make the executable runnable and start it:

```bash
chmod +x UniversalFirmwareExplorer
./UniversalFirmwareExplorer
```

### Windows

Run `UniversalFirmwareExplorer.exe`.

## Basic workflow

1. Choose any firmware or update file.
2. Use **Inspect** to identify the detected format and hash.
3. Use **Extract update** for standard containers.
4. Use **Scan embedded** for raw binaries that contain an archive signature.
5. Use **Extract modules** for Mazda RPCU packages.
6. Use **Decrypt payload.bin** only when you have an authorized AES-128 key.
7. Use **Extract until filesystem** after decryption.
8. Use **Emulate image** with QEMU after determining the target architecture.

## QEMU installation

The **Install QEMU** button detects the operating system and uses the official
package manager. It may request administrator privileges.
