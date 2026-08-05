# guard-dist

Binary distribution channel for the Motivs Guard security gate.

This repository contains compiled bytecode wheels of the Motivs Guard runtime. It does not contain source code.

## Use

The wheel is consumed by Motivs services that integrate the Guard gate. Direct installation is documented per integration. For the Spanish electricity bill comparator that ships with this gate, see [electricity-factura.motivs.ai](https://github.com/Rizos13/electricity-factura.motivs.ai).

## License

Motivs Guard is proprietary software. The wheel is licensed for use within Motivs-authored services and is not redistributable. A formal LICENSE file is in preparation.

## Versions

Each tagged release attaches a single wheel file. The wheel is bytecode-only (`.pyc`); no Python source is shipped. Each release embeds a `BUILD_ID` watermark in the wheel metadata for traceability.

The project was named Motivs SRE through v0.6.2. Wheels up to that release are named `motivs_sre-<version>-py3-none-any.whl`; from v0.7.0 onward they are named `motivs_guard-<version>-py3-none-any.whl`. The import package is `motivs_core` in every version. Releases published before the rename keep their original asset names, so existing pinned URLs continue to resolve.
