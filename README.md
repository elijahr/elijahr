# Hi, I'm Lijah 👋

I've been writing software professionally for close to twenty years and for fun, even longer. What I love most is low-level work: data structures, lock-free concurrency, compiler tooling, developer tooling, realtime/audio, event systems, and programming languages.

I mostly work in Python and Nim, and C when I need it. I ❤️ Nim: it reads clear like Python, has elegant metaprogramming, and compiles fast to native code.

### Concurrency and systems
- **[`lockfree`](https://github.com/elijahr/lockfree)** - lock-free concurrency toolkit for Nim and C: MPMC queues, skip lists, Ctries, broadcast rings, flat combining, work-stealing task pools, 128-bit DWCAS atomics, and NEBR safe memory reclamation. Bounded rings use static allocation with cache-line padded cells. Consolidates `lockfreequeues`, which is one of the community libraries in the Nim compiler's regression test suite, and `nim-debra` (DEBRA+ epoch-based reclamation) behind a single C ABI.
- **[`nim-typestates`](https://github.com/elijahr/nim-typestates)** - compile-time state machine validation for Nim. Invalid transitions don't compile.

### Python, bindings, and FFI
- **[`python-autopxd2`](https://github.com/elijahr/python-autopxd2)** - generates Cython `.pxd` declarations automatically from C headers. I maintain the most widely used fork. Recently refactored onto `headerkit`, replacing the original hand-rolled parser with a real libclang front end.
- **[`headerkit`](https://github.com/axiomantic/headerkit)** - clang-based C/C++ header parsing toolkit in Python, with pluggable backends for generating bindings and interop code. Extracted as a reusable library and now the parsing layer behind `python-autopxd2`.
- **[`ringbuf`](https://github.com/elijahr/ringbuf)** - lock-free single-producer/single-consumer ring buffer for Python and Cython, wrapping Boost.Lockfree so audio callbacks can hand data to Python without the GIL or allocation in the realtime path.
- **[`aiolo`](https://github.com/elijahr/aiolo)** - asyncio-friendly Python bindings for `liblo`, the Open Sound Control library. Cython throughout, so OSC traffic reaches coroutines without blocking the event loop.
- **[`naganim`](https://github.com/elijahr/naganim)** - bidirectional Nim and Python bridge over abi3/abi3t, CFFI, and lock-free asyncio. Targets CPython 3.11 through 3.15 including the free-threaded PEP 703 builds, plus PyPy. Pre-alpha.
- **[`tripwire`](https://github.com/elijahr/tripwire)** - test mocking that makes verification mandatory: every external call is recorded, must be explicitly authorized, and fails at teardown if left unasserted. 27 built-in integrations. Same design in Nim and in Python as `pytest-tripwire`.

### Emulation, DSP, and audio
- **[`coldfire`](https://github.com/axiomantic/coldfire)** - cycle-accurate from-scratch emulator for the Freescale ColdFire family (MCF5407, MCF5307, MCF5249), including the processor in the Clavia Nord Modular G2, plus a model of the Philips ISP1181 USB device controller. Core in Nim, exposed to C and C++ as a static library via CMake. Includes a GDB remote stub, so real GDB attaches to the emulated processor for breakpoint and watchpoint debugging of firmware.
- **[`dsp56300-nim`](https://github.com/elijahr/dsp56300-nim)** - clean-room MIT-licensed Motorola DSP56300/DSP56311 CPU core and peripheral emulator in Nim, behind a pure C11 ABI. Covers the 56-bit Data ALU with fractional multiply-accumulate, non-restoring division and saturation, the 24-bit X/Y/P memory spaces, the address-generation unit with modulo and reverse-carry addressing, and the program control unit.
- **[Nord Modular G2 emulation](https://github.com/axiomantic/gearmulator)** - contributing G2 support to the `gearmulator` and `dsp56300` emulators: the device library and its JUCE plugin, firmware extraction, disassembly and patch-analysis tooling, and a hardware-behaviour test suite, driven by the ColdFire core above. In progress.
- **[`june`](https://github.com/axiomantic/june)** - JUCE framework bindings for Nim, so audio plugins and apps can be written in Nim against JUCE.
- **[`omni56k`](https://github.com/axiomantic/omni56k)** - Motorola DSP56300/DSP56311 24-bit fixed-point assembly and C code generator for the Omni DSL. A backend that emits DSP assembly for a music-DSP language.
- **[`rg2-tools`](https://github.com/axiomantic/rg2-tools)** - Python tooling for the Nord Modular G2 work: firmware extraction, patch analysis, and flash image handling.
- **[`audiomancer`](https://github.com/axiomantic/audiomancer)** - MCP server for AI-assisted music production with TidalCycles.

### Embedded, networking, and tooling
- **[`nimts`](https://github.com/axiomantic/nimts)** - TypeScript and WebAssembly bridge for Nim: Vite integration, sync and async loaders, and a `Future`/`Promise` bridge so Nim async and JS async interoperate.
- **[`nim-esphome`](https://github.com/axiomantic/nim-esphome)** - write ESPHome custom components, device logic, and drivers in Nim, with zero-overhead C++ interop.
- **[`anynng`](https://github.com/elijahr/anynng)** - pure-Nim implementation of the NNG v2.1.0 scalability protocols, compiling to C, JavaScript, and WebAssembly, across TCP, TLS, WebSocket, IPC, UDP, and in-process transports. Pre-alpha.
- **[`renimble`](https://github.com/elijahr/renimble)** - automated dependency updater for Nim, with first-class `.nimble` and `nimble.lock` tracking, version resolution, and grouped pull requests. On the GitHub Actions Marketplace. Fills a gap Dependabot and Renovate do not cover.
- **[`run-on-arch-action`](https://github.com/uraimo/run-on-arch-action)** - GitHub Action that runs CI on non-x86 CPUs (ARM, riscv64, s390x, ...) via QEMU. I have made major contributions.
- **[`spellbook`](https://github.com/axiomantic/spellbook)** - multi-platform harness for AI coding assistants: skills, hooks, and a shared MCP server across Claude Code, OpenCode, Codex, Gemini CLI, and ForgeCode.
- **[`momus`](https://github.com/axiomantic/momus)** - AI code review as a GitHub Action. Works with any LLM provider.

### I also contribute upstream
Most of my recent upstream work is on **[`pynng`](https://github.com/codypiersall/pynng)**, the Python bindings for nanomsg-next-generation, where I have landed 40+ pull requests: NNG v2 support alongside v1, a wait-free C11 MPSC queue for the async engine, PEP 484 type annotations and a `py.typed` marker, pluggable TLS backends, free-threaded CPython support, and a long run of concurrency and fork-safety fixes. I also contribute to **[`nng`](https://github.com/nanomsg/nng)** itself and to **[`nim-lang/redis`](https://github.com/nim-lang/redis)** (Streams API, consumer groups, scanning iterators).

Elsewhere I've merged fixes into the Nim compiler's type system and code generation, Nim ecosystem tools like the [`nph`](https://github.com/arnetheduck/nph) formatter and the [`futhark`](https://github.com/PMunch/futhark) C importer, Nim toolchain support in [`mise`](https://github.com/jdx/mise) and [`vfox`](https://github.com/version-fox/vfox-plugins), [`nixpkgs`](https://github.com/NixOS/nixpkgs), Python's [`Black`](https://github.com/psf/black) and [`Cython`](https://github.com/cython/cython), and C audio libraries like [`RtAudio`](https://github.com/thestk/rtaudio).

### Away from keyboard
I garden indoors and out, get around by bike, DJ, produce house & techno music, and love to dance. I'm also teaching myself to weld, and I like designing and 3D-printing useful things.

Want to talk shop? [LinkedIn](https://www.linkedin.com/in/elijahru) · elijahr@gmail.com · [CV](https://elijahr.github.io/cv) · [Support on Ko-fi](https://ko-fi.com/axiomantic)
