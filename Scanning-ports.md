# How To
To create a port scanner in Rust, you can use the scanner crate. This crate provides a convenient interface for scanning a range of ports for both UDP and TCP protocols.

To use the scanner crate, you will first need to add it to your Cargo.toml file as a dependency:

# Dependency
```cargo
[dependencies]
scanner = "0.1.0"
```

# Code
Next, you can use the scanner crate in your Rust code as follows:
```rust
use scanner::{Scanner, Protocol};

// Create a new scanner for UDP and TCP ports in the range 1 to 1024
let scanner = Scanner::new(Protocol::Both, 1, 1024);

// Scan the ports and print the results
for port in scanner {
    match port {
        Ok(port) => println!("Port {} is open", port),
        Err(err) => println!("Error scanning port: {}", err),
    }
}
```
The scanner crate will iterate over the specified range of ports and attempt to establish a connection using the specified protocol (in this case, both UDP and TCP). If a connection is successful, the port is considered to be open. Otherwise, an error is returned.

You can then use the Ok and Err variants of the scanner iterator to handle the open and closed ports, respectively.