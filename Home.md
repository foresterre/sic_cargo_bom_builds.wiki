### Origin

I use [cargo-bom](https://github.com/sensorfu/cargo-bom) to determine the licenses of my dependencies, and to ensure their license texts are included in builds.
 
For some reason however, a build like `cargo install cargo-bom` failed on the Windows platform.
The build specifically failed on building [ssh2-rs](https://github.com/alexcrichton/ssh2-rs/issues/82), with some obscure error also showing up on building of the [miniz-sys](https://crates.io/crates/miniz-sys) crate. 

Therefore I decided to try and create a working build by using a clean Windows install with just msvc build tools and rust/cargo installed. For future reference, if the build might fail again I've included a MSVC build on the releases page. 

### The issue

I haven't got to determine the exact issue yet. But there are some clues in the [ssh2-rs](https://github.com/alexcrichton/ssh2-rs/issues/82) thread. 

Recently I noticed the build fails for me when the following path where in my `PATH` environments variable:
```
registered clue (`2018-09-13`), assigned clue id `#2` for `clue_sic_cargo_bom_builds`.

name: 'msvc2017 tool in path'
data: 'C:\Program Files (x86)\Microsoft Visual Studio\2017\BuildTools\VC\Tools\MSVC\14.15.26726\bin\Hostx64\x64'
comment: 'When MSVC build tool 2017 are installed and included in the PATH, cargo build fails for miniz-sys.'
```

### Builds

[Aug 27, 2018, Windows, MSVC, nightly-x86_64-pc-windows-msvc (20180827)](https://github.com/foresterre/sic_cargo_bom_builds/releases/tag/build-win64-msvc-0.2.3)
