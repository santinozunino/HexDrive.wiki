# Decryption

HexDrive supports AES-128-CBC decryption for authorized firmware payloads.

## Required information

- Exact 16-byte AES-128 key, entered as 32 hexadecimal characters
- Optional 16-byte IV, entered as 32 hexadecimal characters
- Whether PKCS#7 padding should be removed

The IV defaults to 16 zero bytes when left blank.

## Workflow

1. Extract or choose the encrypted payload.
2. Enter the authorized key.
3. Enter the IV if the format uses a non-zero IV.
4. Select **Decrypt payload.bin**.
5. Choose the decrypted output file.

## Key safety

The key is not stored in the `.kwi` file. Do not use file hashes as a substitute
for the exact key. A hash may only be used when a documented key derivation
process explicitly defines that transformation.

Never share an authorized key publicly. Store it in a secure secret manager.
