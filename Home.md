Here a collection of possible useful information in random order.

## Getting started
Rust-av is currently under heavy development and its crates aren't yet on **crates.io**.
Setting up a work environment requires to prepare layout such as the following:

``` 
mkdir rust_av_root
cd rust_av_root
git clone git@github.com:rust-av/rust-av
git clone git@github.com:rust-av/vpx-rs
git clone git@github.com:rust-av/opus-rs
git clone git@github.com:rust-av/av-vorbis
git clone git@github.com:rust-av/matroska
git clone git@github.com:rust-av/avp
# ... and so on
```

Currently rust-av uses nightly rust, the easiest way to get the correct version is through [rustup](https://www.rustup.rs/).

```
curl https://sh.rustup.rs -sSf | sh
rustup toolchain install nightly
# optionally
rustup default nightly
```
