# 0006. Install a C toolchain in the image

- Status: accepted
- Date: 2026-12-05

## Context

The image keeps only what it needs to start the agent and run mise ([0004](0004-pin-general-tools-in-a-read-only-global-mise-configuration.md)), and toolchains come from mise ([0002](0002-install-toolchains-with-mise.md)). Agents can't install system packages because they run without sudo, and mise can't provide a C compiler or system libraries.

Without a C toolchain, much of what 0002 set out to enable fails:

- Rust can't link, because cargo uses `cc` as its linker.
- npm packages with native addons fail to install unless a prebuilt binary is available, because node-gyp needs `make` and `g++`.
- Go code that uses cgo doesn't build, and `go test -race` doesn't run.
- Python packages without a wheel for the platform fail to install.
- Toolchains that mise builds from source, such as Ruby and Erlang, fail to install.

Separately, prebuilt toolchains that mise installs can link against system libraries that `debian:trixie-slim` lacks, and then fail to run.

## Decision

We will install Debian's `build-essential` (gcc, g++, make, and the libc headers) in the image.

We will add system libraries that toolchains need at runtime, and `-dev` headers that builds need, only when a real failure needs them. We list each one explicitly, even if `build-essential` already pulls it in, so it stays if `build-essential` is ever removed.

## Alternatives considered

- **Only the system libraries that prebuilt toolchains need.** The toolchains run, but Rust, native npm addons, cgo, and source builds still fail.
- **A non-slim base image.** It adds documentation and locales, not a compiler.
- **A C toolchain from mise.** mise has no practical way to provide gcc and the libc headers.
- **Common `-dev` headers up front.** The image grows for libraries most projects never link against.

## Consequences

- Rust, native npm addons, cgo, Python packages without wheels, and source-built toolchains work in agent sessions.
- The image grows by a few hundred MB, and the compiler stays at Debian's version.
- Projects that need other system libraries still fail until we add them to the image and rebuild.
