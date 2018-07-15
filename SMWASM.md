## Requirements for the Spacemesh wasm-based VM and toolchain


### Definitions

- `wasm` - Web assembly specs - the common instruction set, the binary formats, and runtime binding to external libs
- `sm-applets` - aka smart contracts. Blockmesh programs callable by users and other programs using `code transactions`. The Spacemesh global computer is formed by users calling methods on deployed `sm-applets`. Applets can be coded with any high-level language such as Rust that supports compiling to `sm-wasm` binary code and binding to methods in the `sm-std` library at runtime
- `Code Transactions` - transactions calling `sm-applets` deployed on the Spacemesh global computer by users or by other `sm-applets`
- `sm-vm` - The Spacemesh virtual machine executing `programmed transactions` on `sm-applets`
- `sm-wasm` - a deterministic subset of the wasm instructions set. e.g. excluding floating points ops and possible `NaN` floating points ops results depending on operands runtime values. The language of `Spacemesh Applets`
- `sm-rust` - a subset of the Rust programming language that produces valid `sm-wasm` when compiled to wasm
- `Gas` and `Metered Execution` -
- `Gas Injection` -
- `sm-deployer` -
- `sm-vm` - A metered sm-wasm interpreter supporting `metered execution`
- `sm-toolchain` -
- `sm-std` - The spacemesh standard runtime library. Provides bindings to the programs and accounts runtime state and utility functions. Provided in WASM and is bindable from higher-level dialects such as `sm-rust` as part of the toolchain

### Intro



### Related projects
- ewasm
- partity-wasm
