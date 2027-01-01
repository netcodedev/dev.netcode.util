[![Maven Central](https://img.shields.io/maven-central/v/dev.netcode/util.svg?label=Maven%20Central)](https://search.maven.org/search?q=g:%22dev.netcode%22%20AND%20a:%22util%22)

# Java Utilities

This project contains helper functions to be used in Java Projects.

## Features

### Logging

- **`Logger`** — abstract base for custom loggers with `log(LogLevel, String)` and `log(LogMessage)` methods.
- **`LogMessage`** — structured log message carrying a `LogLevel`, message text, and an optional stack trace.
- **`LogLevel`** — levels for grouping messages by importance: `ERROR`, `WARNING`, `INFO`, `SERVER`, `IMPORTANT`.
- **`LogColor`** — ANSI console colors (black, blue, cyan, green, magenta, red, white, and more), including `RESET`.

### Result wrapper

- **`Result<T>`** — a value/error pair with `wasSuccessful()`, `get()` and `getError()`, for returning success or failure without throwing.

### String utilities (`StringUtils`)

- `padLeft` / `padRight` — pad a string to a fixed length.
- `decodeURL` — percent-decode a URL-encoded string.
- `applySha256` — SHA-256 hash of a string.
- `readFileData` — read a file into a byte array.
- `saveToFile` — write a string to a file.
- `stringToMap` — parse `key=value` pairs into a map.
- `chunkInsert` — insert a character every `n` characters.
- `splitStringEvery` — split a string into fixed-length chunks.
- `getFileExtension` — extract a file's extension.
- `bytesToHex` / `hexStringToByteArray` / `hexToString` — hex/byte conversions.

### General utilities (`Utils`)

- `getTime` — current time string.
- `getDate` — current date string.
- `getCaller` / `getCaller(int)` — inspect the calling method/class.

### Collections

- **`LimitedQueue<E>`** — a `LinkedList` that drops the oldest element once it reaches a fixed limit.
