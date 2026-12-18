# Limitations and Safety

HexDrive is intended for lawful firmware research, education, and authorized
entertainment use.

## Current limitations

- Proprietary containers require format-specific parsers.
- Encrypted payloads require the exact authorized key.
- Generic QEMU emulation does not reproduce vehicle hardware.
- A successful decrypt is not proof that the image is safe to execute.
- Filesystem detection supports ext4 and SquashFS signatures.
- Unknown formats are preserved as raw data rather than guessed.

## Safety rules

- Analyze only firmware and systems you are authorized to access.
- Never publish confidential keys, credentials, or personal data.
- Keep original firmware files read-only.
- Use a separate extraction directory.
- Review extracted files before executing anything.
- Do not use the tool to bypass vehicle security or safety controls.
