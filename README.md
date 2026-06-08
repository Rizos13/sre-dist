# sre-dist

Binary distribution channel for the Motivs SRE security gate.

This repository contains compiled bytecode wheels of the Motivs SRE runtime. It does not contain source code.

## Use

The wheel is consumed by Motivs services that integrate the SRE gate. Direct installation is documented per integration. For the Spanish electricity bill comparator that ships with this gate, see [electricity-factura.motivs.ai](https://github.com/Rizos13/electricity-factura.motivs.ai).

## License

Motivs SRE is proprietary software. The wheel is licensed for use within Motivs-authored services and is not redistributable. A formal LICENSE file is in preparation.

## Versions

Each tagged release attaches a single wheel file. The wheel is bytecode-only (`.pyc`); no Python source is shipped. Each release embeds a `BUILD_ID` watermark in the wheel metadata for traceability.
