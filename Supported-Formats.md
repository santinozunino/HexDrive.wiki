# Supported Formats

HexDrive detects and extracts standard formats recursively:

- ZIP
- TAR
- 7-Zip
- GZIP
- BZIP2
- XZ
- Zstandard
- Raw binaries containing embedded standard containers

It also has a dedicated parser for Mazda RPCU packages:

- RPCU package headers
- CAN, SYS, MAIN, UBOOT, and SECURELOADER module boundaries
- Raw payload extraction

## Proprietary formats

A proprietary automotive container is not automatically understood by format
signature scanning. A format-specific parser and, for encrypted payloads, the
authorized key are required.

HexDrive preserves unknown files as `raw.bin` and scans them for embedded
standard container signatures.
