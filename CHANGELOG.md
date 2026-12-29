# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/).

This changelog was assembled from the git history and checked against the tags and the GitHub
releases. Notes on how to read it:

- A release is a version of the `emulator-2a` crate (the CLI/TUI) as set in its `Cargo.toml`. Its
  date is the date of its GitHub release if it has one (3.0.6, 5.0.0, 6.1.0, 7.0.1, 8.0.1, 8.1.1
  and 8.2.0 do), otherwise the date of the commit that set that version. Some versions are tagged
  on another commit than the one that set the version; this is noted under the version. The
  matching `emulator-2a-lib` version is given where the library has been a separate crate (since
  2021-01-28).
- Before the repository was split into two crates (2021-01-28), the library was a module of the
  single `2a-emulator` package. Library entries before that describe that module.
- Many versions before 7.0.0 were bumped on almost every commit. Where several consecutive
  versions are listed under one heading, the heading names the last of them.
- Breaking changes of the CLI or the public library API are marked **Breaking**.

## [Unreleased]

### Fixed

- **CLI, library:** the runner stopped as soon as the machine halted, even if a reset was still to
  come. It now goes on until the last reset within the cycle limit has been executed (#47).

## [8.3.0] - 2026-12-10

`emulator-2a-lib` 0.4.0. Covers everything after 8.2.1 / lib 0.3.4.

### Added

- Minibus interrupts of the MR2DA2, in edge and level mode, from all seven sources. The UART still
  raises no interrupt.
- Interrupt timer interrupts. The timer counts every clock edge, also during memory wait states
  and while the machine is halted.
- Square wave generator for UIO1 to UIO3, starting low so that the first edge is a rising one:
  - **CLI:** `run` accepts `--uioN-square CYCLES` and `--uioN-freq FREQUENCY`, which exclude each
    other per pin.
  - **CLI:** the TUI accepts `square UIOn = <cycles | frequency>`, where `0` stops the wave.
    `set UIOn` and `unset UIOn` cancel a running wave.
- **CLI:** configurable CPU clock, `--clock FREQUENCY` for `run` and `interactive` and
  `set CLOCK = ...` in the TUI. It does not change what a program does. It sets the displayed
  frequency and the pace of auto-run in the TUI, and the conversion from Hertz to cycles for the
  square waves. The default is 3.6864 MHz.
- **Library:** `machine::DEFAULT_CLOCK_FREQUENCY`, `machine::half_period_for_frequency` and
  `RunnerConfig::uio_squares`.
- Test program `testing/programs/27-uio1-polling-counter.asm`.

### Changed

- **Breaking (library):** `emulator-2a-lib` now uses `bitflags` 2. The flag types `DASR`, `DAISR`,
  `DAICR`, `MISR`, `Instruction` and the microprogram RAM `Word` have the `bitflags` 2 API and
  derive `Debug`, `Clone`, `Copy`, `PartialEq`, `Eq`, `PartialOrd`, `Ord` and `Hash` explicitly.
- Updated dependencies of both crates to current versions (for example `colored` 3, `thiserror` 2,
  `derive_builder` 0.20, `fern` 0.7).
- **CLI:** command line parsing moved from `structopt` to `clap` 4. Arguments and subcommands are
  unchanged, but the generated `--help` output may be formatted differently.
- **CLI:** the unmaintained `atty` crate was replaced by `std::io::IsTerminal`, which needs a
  Rust toolchain that has it (stable since 1.70).
- The Rust toolchain is pinned in `rust-toolchain.toml` (1.94.0). The old `[*.metadata.nix]`
  tables in the `Cargo.toml` files, which asked for nightly, were removed.
- The Nix flake was rewritten on `blueprint` with a `fenix` toolchain and builds the CLI with
  `buildRustPackage`. The `dream2nix` setup (`projects.toml`) is gone.
- Level interrupts follow the level of their source and are sampled every cycle. Before, they
  stayed asserted once they had been raised.
- `RETI` also clears the timer and bus flags in the MISR, not only the key flags. As for the key
  flags, the exact timing is a guess, see #34.
- `cpu_reset` clears a pending level interrupt.
- **Breaking (library):** `MISR::UART_INTERUPT_PENDING` is now `MISR::UART_INTERRUPT_PENDING`.

### Fixed

- Interrupt timer divisors: `div1` was written to `div2`, and the upper half of `div3` was shifted
  by 7 instead of 8 bits.
- **Library:** `Board::get_fan_period` returned 0 for every input.
- **Library, assembler:** `.BYTE n` moved every following label by `n` bytes too far.
- **Library, assembler:** labels and `.EQU` constants are matched case-insensitively by the
  compiler, as they already were by the parser. Before, a mismatch caused a panic.
- **CLI:** the panic message for an unreadable logfile had a typo.
- **CLI:** the TUI took the crystal frequency of 7.3728 MHz for the CPU clock. It displayed twice
  the real frequency and auto-run ran twice as fast as the real machine. The clock is 3.6864 MHz,
  as measured on the hardware (#57).
- **CLI:** square waves started with `square` keep their own phase. Starting a second wave no
  longer shifts the first.

## [8.2.1] - 2022-06-26

`emulator-2a-lib` 0.3.4.

### Changed

- Updated lockfiles and fixed new linter warnings. No behaviour change.
- Nix packaging: the flake was simplified, its input pinned to the stable nixpkgs branch, and a
  Cachix workflow was added to CI.

## [8.2.0] - 2021-08-25

### Added

- **CLI:** the interactive session now shows a notification when `load` fails (invalid path or
  source file) or when the input is not understood. Press any key to dismiss it. Before, a failed
  `load` gave no feedback at all (#53).
- A Nix flake for building and developing the project.

## [8.1.4] - 2021-06-24

`emulator-2a-lib` 0.3.3.

### Changed

- **Library:** the `Display` output of `ByteCode` (and the `Debug` output of its entries) now
  prefixes bytes with `0x`, so that hex bytes cannot be mistaken for decimal numbers.

## [8.1.3] - 2021-06-24

`emulator-2a-lib` 0.3.2.

### Fixed

- **Library:** `TST` was compiled to the wrong opcode (`0b0110_1xxx` instead of `0b0100_1xxx`, one
  bit flipped), so programs using it did something else. Tests that check the opcode and the
  resulting flags were added (#51).

### Added

- **Library:** `RawMachine::registers_mut` and `From<parser::Register> for RegisterNumber`.

## [8.1.2] - 2021-06-02

### Fixed

- **CLI:** panics are written to the log, and the log is printed after the interactive session even
  if the TUI panicked (#48). The log is now printed to stderr instead of stdout.
- **CLI:** building without the `interactive-tui` feature failed because of an import of an
  optional dependency.

## [8.1.1] - 2021-04-09

`emulator-2a-lib` 0.3.1.

### Added

- **Library:** `Machine::new_with_program`, which loads a program before the configuration is
  applied.

### Fixed

- **CLI, library:** command line settings for the machine inputs were ignored when
  a program was given, because loading the program triggered a master reset afterwards (#46).
- **Library:** program counter supervision panicked when no program was loaded (program size
  `AUTO`/`UNSET`). It now assumes that the program counter can only be zero in that case.

### Changed

- Dropped the `rand` dependency of the CLI. More test programs and a README update (`next`
  command).

## [8.1.0] - 2021-03-09

`emulator-2a-lib` 0.3.0.

### Added

- **Library, assembler:** the `.DW` instruction, which defines 16-bit words in big-endian order
  (#43).
- **CLI:** `-v` flag, which can be repeated, to select the log level (error by default, then warn,
  info, debug, trace).
- `CONTRIBUTING.md`.

### Changed

- **CLI:** logs are cached while the interactive TUI is running, so that they do not scramble the
  screen, and are printed once the TUI exits. If stderr is redirected, they are not replayed (#12).

### Removed

- The unused `Makefile`.

## [8.0.2] - 2021-03-02

`emulator-2a-lib` 0.2.0.

### Added

- **Library:** program counter supervision. A program can stop with an error when the program
  counter leaves the program (#15).
- **Assembler:** the `*PROGRAMSIZE` directive can be specified in the source (#15).

### Changed

- **Breaking (assembler):** `.EQU` accepts only `.EQU <LABEL> <NUMBER_IN_DEC>` (#39). `.DB` accepts
  only hex, binary or decimal bytes, no labels (#38). Programs that relied on other forms no longer
  parse.

## [8.0.1] - 2021-02-23

`emulator-2a-lib` 0.1.5.

### Changed

- **Breaking (library):** renamed the parser types and variants that violated Rust naming
  (`RegisterDI` to `RegisterDi`, `RegisterDDI` to `RegisterDdi`, and the matching `Source` and
  `Destination` variants).

## [8.0.0] - 2021-02-23

### Removed

- **Breaking (CLI):** the `2a-emulator test` subcommand and the test file format were removed. Use
  `2a-emulator run ... verify ...` instead.

## [7.1.1] - 2021-02-23

`emulator-2a-lib` 0.1.4.

### Added

- **CLI:** `2a-emulator run` accepts `--reset <CYCLE>` and `--interrupt <CYCLE>`, both repeatable.
  They reset the machine or trigger a key edge interrupt before the given cycle.
- **Library:** the runner can issue resets and interrupts at configured cycles.
- **CLI:** the `next [N]` command in the interactive session emulates the next `N` cycles.
- More programs under `testing/programs`, with tests for `.ORG`, `.BYTE`, `.DB`, `.EQU` and the
  stack, and a check of the key interrupt bits in the MISR.

### Changed

- **CLI:** the file name is highlighted in the interactive session.

### Fixed

- **CLI:** the speed of the automatic run in the interactive session was ten times too low
  because of an obsolete sleep call. It now aims at the real machine's 7,372,800 cycles per
  second, and the frequency display works again (#20, #21).
- **Library:** RAM was not cleared when a program was loaded (lib 0.1.3).

## [7.0.1] - 2021-02-01

`emulator-2a-lib` 0.1.2.

### Added

- **Library:** a runner (`emulator_2a_lib::runner`) that emulates a program for a number of cycles
  and checks expectations, including key interrupts. The CLI's `run` command now uses it.
- **Library:** a usage example for `Machine`, and benchmarks.
- **Library:** an optional, experimental `wasm` feature, which pulls in `wasm-bindgen`.

### Changed

- The repository was split into the two crates `emulator-2a` and `emulator-2a-lib` (2021-01-28,
  library version 0.1.0).
- **Library:** `Machine::cpu_reset` and `Machine::master_reset` replace the single `reset`, which
  is removed (lib 0.1.1; it was deprecated first).
- Removed the `failure` dependency. `pprof` is only used on Unix.

### Fixed

- **CLI, library:** key interrupts did not work correctly (#36).
- **CLI:** a completion bug in the interactive input that was introduced by lint fixes.
- Tests on Windows.

## [7.0.0] - 2021-01-14

The tag `v7.0.0` (2021-01-28) is on the repository restructure that is listed under 7.0.1, so the
tagged tree already has both crates. There is no GitHub release for 7.0.0; it was released as part
of 7.0.1.

### Changed

- **Breaking (library):** stack size handling was reworked. `Machine::load` loads a `ByteCode` and
  now also updates the stack size. `load_program` was renamed to `load_raw`, and the deprecated
  functions (`fill_memory` and others) were removed.
- A program that does not set `*STACKSIZE` gets the default stack size (#16). `*STACKSIZE NOSET`
  leaves the stack size unchanged.

### Added

- **Assembler:** `*STACKSIZE 0`.
- CI that runs the tests, and programs under `testing/programs` that verify the stack size
  supervision.

## [6.1.0] - 2020-12-10

Released as `v6.1.0` together with 5.0.1 and 6.0.0, which were not released on their own. 5.0.1
was set on 2020-07-07, 6.0.0 and 6.1.0 on 2020-08-16.

### Changed

- The assembler parser, which was a separate repository (`2a-parser`), was merged into this
  project.

## [6.0.0] - 2020-08-16

### Changed

- The `machine` core was rewritten and separated into a reusable library with its own API
  (`Machine` and the raw machine), documented and tested. The assembler compiler moved into it.
- The interrupt source is now part of the correct register of the extension board (internal
  behaviour only).

## [5.0.1] - 2020-07-07

### Fixed

- **CLI:** failed `load PATH` commands no longer scramble the screen with error logs (#11). This
  also removed the feedback that `load` had given, which came back in 8.2.0.

### Changed

- The usage documentation was extended and moved into the README and the crate docs, and
  `Benutzerhandbuch.pdf` was removed (#10). `Cargo.lock` was dropped for the time being (#9).
- The README got screenshots of the interactive mode and an explanation of the commands.

## [5.0.0] - 2020-07-06

### Changed

- **CLI:** the interactive TUI was overhauled (#7): modular widgets, a new right sidebar, a
  program display, widgets for the parts that can be shown, with less colour. Fixed an
  off-by-one panic and the interface width, and the program display is updated after `load`.

## [4.2.1] - 2020-07-06

Covers 4.0.1 to 4.2.1.

### Added

- **CLI:** `2a-emulator run PROGRAM CYCLES` emulates the machine for a number of clock cycles and
  prints the results. Inputs are given as arguments.
- **CLI:** `2a-emulator run ... verify` checks the final state (`--state`, `--fe`, `--ff`) and
  fails otherwise.

### Fixed

- **CLI:** the terminal is restored reliably, even after a panic, using a scope guard.

## [4.0.0] - 2020-06-28

### Changed

- **Breaking (CLI):** the command line interface was rebuilt on subcommands (`structopt` instead
  of `clap` 2 with a YAML file). The old `2a-emulator [FLAGS] [PROGRAM]` form with
  `--interactive`, `--check` and `--test` is replaced by `2a-emulator interactive [PROGRAM]`,
  `2a-emulator verify PROGRAM` and `2a-emulator test PROGRAM TEST`. Starting without arguments
  opens an interactive session. The machine input options (`--irg`, `--i1`, `--no-j2`
  and so on) moved to the `interactive` and `run` subcommands and were partly renamed; see their
  `--help`.

## [3.1.0] - 2020-06-26

Covers 3.0.9 to 3.1.0.

### Changed

- **CLI:** the TUI is an optional Cargo feature, `interactive-tui`. Without it, starting an
  interactive session reports an error.

### Fixed

- The negative and carry flags were swapped.
- The interrupt timer compared its values in the wrong order and with wrong operator precedence,
  so that it never matched.
- Board state was wrong until the first update, and a comparator update was missing.
- Modifiers are ignored when handling line input (this fixes typing upper-case letters).
- A typo in the help window.

## [3.0.8] - 2020-02-07

Covers 2.0.0 to 3.0.8. The tag and GitHub release `v3.0.6` (2020-01-29) lies in this range. Its
notes name a stable and tested release with a dynamic help menu, rudimentary completion in the TUI
and a simple testing environment.

### Changed

- **CLI:** the input parser of the interactive session was replaced by a `nom`-based one that
  is more flexible, and the help texts were updated.
- Internal: the machine state is a `State` enum, and several optimisations.

### Fixed

- **CLI:** crash on too small terminals.

## [1.0.0] - 2019-12-01

First release, from the development history of 0.1.0 to 0.23.1 (2019-04 to 2019-12). It contains:

### Added

- A TUI emulator for the Minirechner 2a with the machine core (ALU, registers, bus, microprogram
  RAM, interrupts and external board) and an assembler for `mrasm` programs.
- `2a-emulator PROGRAM` for the interactive session, `--check` to validate a source file and
  `--test` to run test files against a program, with a non-zero exit code if a test fails (#7).
- Interactive commands such as `load`, `show` (register block, memory) and `set ...` with
  completion, key press highlighting, and a help menu (#30).
- Stack size supervision (#17) and resets of the external board.
- Stop and error stop as test expectations (#32). A `FOR` block is mandatory in tests (#31).

### Fixed

- `.ORG` with a label is not allowed anymore (#13), and other `.ORG` fixes.
- Fan frequency calculation (#35), hangups when `asm_step` is active (#39), and the output of
  `--check` and of test results (#36, #38).

[Unreleased]: https://github.com/MalteT/2a-emulator/compare/v8.3.0...main
[8.3.0]: https://github.com/MalteT/2a-emulator/compare/v8.2.0...v8.3.0
[8.2.0]: https://github.com/MalteT/2a-emulator/compare/v8.1.1...v8.2.0
[8.1.1]: https://github.com/MalteT/2a-emulator/compare/v8.0.1...v8.1.1
[8.0.1]: https://github.com/MalteT/2a-emulator/compare/v7.0.1...v8.0.1
[7.0.1]: https://github.com/MalteT/2a-emulator/compare/v7.0.0...v7.0.1
[7.0.0]: https://github.com/MalteT/2a-emulator/compare/v6.1.0...v7.0.0
[6.1.0]: https://github.com/MalteT/2a-emulator/compare/v5.0.0...v6.1.0
[5.0.0]: https://github.com/MalteT/2a-emulator/compare/v3.0.6...v5.0.0
[1.0.0]: https://github.com/MalteT/2a-emulator/releases/tag/v1.0.0
