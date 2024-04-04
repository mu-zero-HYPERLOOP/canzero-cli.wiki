Updating the pi can be anoying especially for rust projects, where a internet connection in often required to even build.
Therefor it's often easier to cross compile the project and transfter the binary over scp to the raspberry pi!

## Cross compiling Rust
- Install [cross](https://github.com/cross-rs/cross)
- Install docker 
- Start the docker deamon
- Install the rust-std for the platform
```$ rustup target add <arm-toolchain>```

The raspberry pi requires the ```armv7-unknown-linux-gnueabihf``` arm toolchain, there is no need to install it locally on your machine, 
cross will build a docker container to cross-compile the binary.

The binary can then be build with
```
cross build --release --target=armv7-unknown-linux-gnueabihf
```
