# `CANzero`

> A CAN communication toolchain developed for mu-zero HYPERLOOP.


## Getting Started
### Dependencies
- [cross](https://github.com/mu-zero-HYPERLOOP/can-cli-rs/wiki/Cross%E2%80%90compiling-for-the-raspberry-pi) for cross-compiling for the raspberry pi
- can-utils for running the tcp server/ client.

### Installing
Simple to install the CLI
```
$ cargo install --git="https://github.com/mu-zero-HYPERLOOP/can-cli-rs"
```
For installing it on a remote platform
```
$ canzero update server --host=<ip>
```
### Updating
To update the CLI locally run
```
$ canzero update self
```
For updating the CLI on a remote platform run 
```
$ canzero update server --restart --host=<ip>
```

the ```--host``` option is only required on the first installation. Or if the TCP server is not currently running.
