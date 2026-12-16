# Quill

## Description
Quill, an asynchronous low-latency C++ logging library (header-only)

## Source
`src/` is the upstream release 14.1.0: its official archive `quill-14.1.0.zip`, unpacked byte
for byte. `UPSTREAM` records where it comes from and its digest. `src/` is never edited. Quill
14 creates a logger from a runtime list of sinks (`Frontend::create_or_get_logger` with a
`std::vector`), which our patched 7.2.2 (branch `v7.2.2_dynamic_sinks`) added.

## Build and release
Built and released from hal177/thirdparty (`packages/quill`) as `pulmera-quill-14.1.0-dev`,
the SDK package only: the library is header-only. Its release is `v14.1.0` of this repository.

## License
MIT: `src/LICENSE`.
