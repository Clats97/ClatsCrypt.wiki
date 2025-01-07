Why is Argon2i used for key derivation?
Argon2i is highly resistant to side-channel attacks and brute force, making it suitable for deriving cryptographic keys from passwords.

Can this be used for AES-192 or AES-256?
Yes, there are a totaql of 3 python scripts for 128, 192, and 256 bit keys. alternatively, you can simply modify the key size (KEY_SIZE) and round count (ROUND_COUNT) in the script to support these variants.

Is this implementation fully AES-compliant?
The implementation is largely compliant. However, MixColumns use a simplified version.
