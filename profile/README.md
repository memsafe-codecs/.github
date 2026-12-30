# memsafe-codecs

**Image and video codecs in pure, safe Rust.** No C, no `unsafe`.

A codec reads files that come from anyone, and in C or C++ a damaged file can corrupt memory. Safe Rust
rules that out: here a damaged file gives an error.

## Heifer

[Heifer](https://github.com/memsafe-codecs/Heifer) reads and writes HEIC, HEIF and AVIF images, for Rust,
JavaScript, the browser and the command line.

**[Try it in your browser](https://memsafe-codecs.github.io/Heifer/)**: your photos stay on your device.

| For | Get it |
|---|---|
| Rust | `cargo add heifer` |
| JavaScript | `npm install heifer-js` |
| Command line | `cargo install heifer-cli` |

[Documentation](https://docs.rs/heifer) · [Benchmarks](https://github.com/memsafe-codecs/Heifer/blob/main/docs/BENCHMARKS.md) · [Report a vulnerability](https://github.com/memsafe-codecs/Heifer/security)
