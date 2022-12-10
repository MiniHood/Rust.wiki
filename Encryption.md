# Examples
This code shows how to encrypt and decrypt strings in Rust

```rust
use std::error::Error;

use aes_gcm::{
    aead::{generic_array::GenericArray, Aead, NewAead},
    Aes128Gcm,
};
use hkdf::{Hkdf, Sha256};

fn encrypt(key: &[u8], message: &str) -> Result<Vec<u8>, Box<dyn Error>> {
    let key = GenericArray::from_slice(key);
    let aead = Aes128Gcm::new(key);
    let nonce = aead.generate_nonce();
    let ciphertext = aead.encrypt(nonce, message.as_bytes())?;
    let mut result = Vec::new();
    result.extend_from_slice(&nonce);
    result.extend_from_slice(&ciphertext);
    Ok(result)
}

fn decrypt(key: &[u8], encrypted_message: &[u8]) -> Result<String, Box<dyn Error>> {
    let key = GenericArray::from_slice(key);
    let aead = Aes128Gcm::new(key);
    let nonce = &encrypted_message[..12];
    let ciphertext = &encrypted_message[12..];
    let decrypted_message = aead.decrypt(nonce, ciphertext)?;
    Ok(String::from_utf8(decrypted_message)?)
}

fn main() -> Result<(), Box<dyn Error>> {
    let key = [0; 16];
    let message = "Hello, world!";
    println!("Original message: {}", message);

    // Encrypt the message.
    let encrypted_message = encrypt(&key, message)?;
    println!("Encrypted message: {:?}", encrypted_message);

    // Decrypt the message.
    let decrypted_message = decrypt(&key, &encrypted_message)?;
    println!("Decrypted message: {}", decrypted_message);

    Ok(())
}
```

This code uses the aes_gcm and hkdf crates to encrypt and decrypt strings using the AES-GCM algorithm. It generates a nonce and encrypts the message using the Aes128Gcm type from the aes_gcm crate. It then stores the nonce and ciphertext in a Vec<u8> and returns it.

To decrypt the encrypted message, it extracts the nonce and ciphertext from the Vec<u8>.