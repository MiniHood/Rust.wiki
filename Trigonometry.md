To do trigonometry with Rust, you can use the std::f64::consts module, which provides constants for the common trigonometric functions, such as PI for π and FRAC_PI_2 for π/2.

Here is an example of how to use the std::f64::consts module to do trigonometry in Rust:
```rust
use std::f64::consts::{PI, FRAC_PI_2};

fn main() {
    let angle = FRAC_PI_2; // The angle in radians

    // Calculate the sine of the angle
    let sin = angle.sin();
    println!("sin({}) = {}", angle, sin);

    // Calculate the cosine of the angle
    let cos = angle.cos();
    println!("cos({}) = {}", angle, cos);

    // Calculate the tangent of the angle
    let tan = angle.tan();
    println!("tan({}) = {}", angle, tan);
}
```

This code uses the sin, cos, and tan methods from the std::f64::consts module to calculate the sine, cosine, and tangent of a given angle. These methods take the angle in radians and return the corresponding trigonometric function value.

In addition to the sin, cos, and tan methods, the std::f64::consts module also provides other constants and methods for working with trigonometry, such as the asin, acos, and atan methods for calculating the inverse trigonometric functions. You can read the documentation for this module to learn more about the available features and how to use them.