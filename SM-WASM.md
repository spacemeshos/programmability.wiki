## Motivation
This repo contains the design docs and a high level overview of `sm-wasm`. SpacemeshOS is a blockmesh operating system designed to run a base cryptocurrency (Spacemesh Coins), smart contracts and tokens. sm-wasm is the  technology included in Spacemesh to enable programmable money. Our goal is to provide a modern and robust smart contracts toolchain and vm based on wasm.

## About WASM

> WebAssembly (abbreviated Wasm) is a binary instruction format for a stack-based virtual machine. Wasm is designed as a portable target for compilation of high-level languages like C/C++/Rust, enabling deployment on the web for client and server applications.

https://webassembly.org

### Reasons for building a wasm-based VM and toolchain for modern smart contracts
1. Extensive programming languages support - rust, AssemblyScript, c, c++. Developers can choose any language and toolset that supports compilation to wasm. Developers are not limited to domain-specific languages such as Solidity and can use their fave general purpose programming language  
2. Lower gas costs - many ops will cost less in terms of estimated CPU cycles compared to the EVM CPU cycles due to better use of variable types beyond int256 for most operations
3. Large ecosystem  - wasm interpeters, jit compilers, plugins, etc... There's no need to build an ad-hoc smart contracts VM from scratch - a robust VM that is designed to use in other applications such as [Chrome V8](https://en.wikipedia.org/wiki/Chrome_V8) may be utilized 
4. Wasm tech is not controlled by any one entity and is patent-free - it is a consortium based standard with support of all browser makers
5. Good industry momentum behind wasm - all major browsers support it. The tech is mature to a level that real complex apps can run in wasm in the browser. e.g. Unreal gaming engine 4

### Wasm-based VM concerns
1. Wasm is a relative young tech and likely introduces new smart contract attack surfaces
2. Metering injection to wasm code and code validation at deploy time is complex and may introduce new security risks

### Design rational
> Define a portable, size- and load-time-efficient binary format to serve as a compilation target which can be compiled to execute at native speed by taking advantage of common hardware capabilities available on a wide range of platforms, including mobile and IoT.

Please read the [wasm design docs](https://github.com/WebAssembly/design) and the full [design rationale](https://github.com/WebAssembly/design/blob/master/Rationale.md).

### Glossary

- `wasm` - Web assembly specs - the common instruction set, the [binary format](https://github.com/WebAssembly/design/blob/master/BinaryEncoding.md), and runtime binding to external libs
- `sm-wasm` - a deterministic subset of the wasm instructions set. e.g. excluding floating points ops and possible `NaN` floating points ops results which have an undefined sign bit. sm-wasm is the language of `sm-applets`
- `sm-applets` - aka smart contracts. Blockmesh programs callable by users and other programs using `code transections`. The Spacemesh global computer is formed by users calling methods on deployed `sm-applets`. Applets can be coded with any high-level language such as Rust that supports compiling to `sm-wasm` binary code and binding to methods in the `sm-std` library at runtime
- `sm-applet interface` - the structure of every `sm-applet` module. e.g. what imported namespaces are allowed, what symbols should be exported and what exception handler should be called on an exception.
- `Code Transactions` - transactions calling `sm-applets` deployed on the Spacemesh global computer by users or by other `sm-applets`
- `sm-vm` - The Spacemesh virtual machine. It is a metered `sm-wasm` interpreter supporting `metered execution` of `code transactions`
- `sm-rust` - a subset of the Rust programming language that produces valid `sm-wasm` when compiled to wasm
- `Metered Execution` - Runtime sm-applets methods execution that implements gas metering and determines the amount of gas used by a method execution at runtime
- `Gas Injection` - The process of injecting `metered execution` wasm code to `sm-applets`. The injection transforms compiled sm-wasm code to deployable sm-wasm code for metered execution
- `sm-deployer` - A runtime component which is a part of the Spacemesh full node software package that: (1) validates sm-wasm code, (2) injects gas metering code to `sm-applets` and (3) creates a deployable wasm binary
- `sm-toolchain` - The developers tools that enable writing, debugging, testing and deploying `sm-applets`
- `sm-std` - The spacemesh standard runtime library. Provides bindings to the programs and accounts runtime state and utility functions. Provided in WASM and is bindable from higher-level dialects such as `sm-rust` as part of the toolchain
- `sm-std-interface` - The interface definitions for the methods provided by and implemented by `sm-std`
- `sm-debug` - a runtime library for debugging `sm-applets` in testnets
- `applet interface` - The interface definition of an applet
- `Spacemesh App` - The Spacemesh client app (Wallet, Dashboard and Smart Con)

### Project Goals
- Fully specify sm-wasm opcodes, injected metered code, the vm, the metering process, the std-library and the various tools used in the main dev workflows.
- Provide tutorials, walkthroughs and examples for coding, testing and deploying smart contracts in rust to the Spacemesh testnet and mainnet
- Specify a substet of wasm to remove some local non-determinism. e.g. floating points ops

### Resources and Relevant Projects

The 2 projects employ slightly different design decisions but are otherwise mostly similar in their scopes and capabilities.
- [ewasm](https://github.com/ewasm/design)
- [partity-wasm](https://github.com/paritytech/pwasm-tutorial)
- [wagon](https://github.com/go-interpreter/wagon)
- [evmvc](https://ethereum.github.io/evmc/)

### Get up to speed on WASM smart contracts tech
- Do the [parity-wasm-tutorial](https://github.com/paritytech/pwasm-tutorial)
- Watch these videos: [video 1](https://www.youtube.com/watch?v=2qXdPKlGh9g), [video 2](https://www.youtube.com/watch?v=Adcn-L59LRs)
- [EIP48](https://github.com/ethereum/EIPs/issues/48)

---

# Use Cases

## Developer Main Use Case
1. Write an applet in a high-level language
2. Compile applet to `sm-wasm`
3. Deploy applet to a testnet (this includes sm-wasm validation)
4. Debug applet on a testnet - read state and execute code transactions
5. Deploy applet to mainent
6. Perform additional tests on mainent - read state and execute code transactions

Reading applet state and execution of code transactions should be done via the wallet or via the Spacemesh API exposed by a full node or via the `Spacemesh Gateway` endpoint.

## User Main Use Case
1. Read current applet state
2. Execute a `programmed-transaction`

The user use cases will be implemented in the Spacemesh Wallet. The Wallet need to be able to accept an applet's interface and deployed address to generate the UI to work with the contract until the Spacemesh SDK ships with full support for smart contracts.

# Epics
- Specify `sm-wasm` valid wasm instructions-set
- Specify `sm-std-interface` api
    - Read blockmesh state
    - Concrete types (big int, hash, address, etc...)
- Implement `sm-std` lib in Spacemesh node
- Specify the common `sm-applets interface`
- Specify `sm-applet` interface
    - Canonical format
    - Representation of exported readable state
    - Definition of exported transactional methods
- Specify state initialization in `sm-wasm`
    - e.g. Deployer() method to initialize state
- Specify local vars and memory usage in `sm-wasm`
    - e.g. GetLocal() and SetLocal()
    - Runtime memory allocation pattern
- Build `sm-wasm` metered execution gas costs model
    - Cost for each opcode
    - Cost for each sm-std method call
    - Cost for local variables
    - Cost for additional ram allocation
    - Out of gas exception handling
- Design and implement `sm-debug` `lib in Spacemesh node
- Design and implement `sm-deployer` in Spacemesh node
    - Validate sm-wasm instructions set
    - Implement `gas-injection` into Applet's `sm-wasm` code
    - Create deployable applet wasm module (including state initialization)
    - Create the applet's `sm-applet interface`
- Design and implement `sm-vm` `metered execution` of `code transactions`
- Specify `sm-applets` module format
    - exported shared memory
    - exported entry points
- Specify sm-rust, sm-c, sm-c++, sm-typescript, etc... dialects
    - Subset of a higher-level language that is compiled to valid sm-wasm instruction set
    - Spec must exclude language features which produces invalid sm-wasm instructions.
- Specify `sm-toolchain` components
    - Supported high-level languages
    - Supported wasm compilers for each supported high-level language
    - Deploy applet via `Spacemesh App` (debug and productions deployments)
    - Debug and log info in `Spacemesh full node`
    - Execute `code transactions` from the `Spacemesh App`
