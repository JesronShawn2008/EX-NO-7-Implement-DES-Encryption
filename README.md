# EX-NO-7-Implement-DES-Encryption

## Aim:

To use the Data Encryption Standard (DES) algorithm for a practical application, such as securing sensitive data transmission in financial transactions.

## ALGORITHM:

1. DES is based on a symmetric key encryption technique that encrypts data in 64-bit blocks.
2. DES uses a Feistel network structure with 16 rounds of processing for encryption.
3. DES has a 64-bit key, but only 56 bits are used for encryption (the remaining 8 bits are for parity).
4. DES applies initial and final permutations along with 16 rounds of substitution and permutation transformations to produce ciphertext.

## Program:

```
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#include <openssl/des.h>

void handleErrors() {
    fprintf(stderr, "An error occurred during encryption/decryption.\n");
    exit(1);
}

int main() {
    // DES requires a 64-bit (8-byte) key
    // (56 bits effective key + 8 parity bits)
    unsigned char key_str[] = "SecKey77"; 
    DES_cblock key;
    DES_key_schedule schedule;

    // Copy and set up the key parity
    memcpy(key, key_str, 8);
    DES_set_odd_parity(&key);

    // Set up the key schedule for encryption/decryption
    if (DES_set_key_checked(&key, &schedule) != 0) {
        handleErrors();
    }

    // Input data must be a multiple of 8 bytes (64 bits) for standard block DES
    unsigned char input[] = "FinTrans"; // Exactly 8 bytes for demonstration
    unsigned char ciphertext[8];
    unsigned char decryptedtext[8];

    printf("--- DES Encryption and Decryption Demonstration ---\n");
    printf("Original Plaintext : %s\n", input);

    // 1. Encrypt the 64-bit block
    DES_ecb_encrypt((const_DES_cblock *)input, (DES_cblock *)ciphertext, &schedule, DES_ENCRYPT);

    printf("Ciphertext (Hex)   : ");
    for (int i = 0; i < 8; i++) {
        printf("%02X ", ciphertext[i]);
    }
    printf("\n");

    // 2. Decrypt the 64-bit block back to plaintext
    DES_ecb_encrypt((const_DES_cblock *)ciphertext, (DES_cblock *)decryptedtext, &schedule, DES_DECRYPT);

    printf("Decrypted Text     : ");
    for (int i = 0; i < 8; i++) {
        printf("%c", decryptedtext[i]);
    }
    printf("\n");

    printf("\nResult: The program is executed successfully\n");
    return 0;
}
```


## Output:
<img width="533" height="207" alt="image" src="https://github.com/user-attachments/assets/7a27ef3f-93d4-4671-aab5-a19e209e0cb1" />


## Result:
  The program is executed successfully

