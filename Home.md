# PESLite

Open-source, lightweight, multirate, and extensible power electronics simulator in Python.

> This wiki documents the current development version on the `main` branch. For released
> versions and changes, see [GitHub Releases](https://github.com/lonaparte/PESLite/releases) and
> the [changelog](https://github.com/lonaparte/PESLite/blob/main/CHANGELOG.md).

PESLite supports:

- converter networks described by readable YAML simulation files;
- switching, PWM-period-averaged and ideal averaged bridge models;
- grid-following and grid-forming control;
- fixed-step, adaptive and multirate integration;
- ADC/PWM timing, digital control, protection and energy accounting;
- events and continuation from saved states;
- export as a standalone C++17 simulator.

The power circuit uses SI units. Controller quantities ending in `_pu` use each converter's own
per-unit base.

## Installation

```bash
pip install peslite
```

PESLite requires Python 3.10 or newer.

## Quick start

Run a bundled example:

```bash
peslite gfl-example
```

The results are streamed to `output/gfl-example/`. A simulation file can be run in the same way:

```bash
peslite case.pes
```

See [Getting Started](Getting-Started) to create a case and inspect its results.

## Guides available now

- [Getting Started](Getting-Started)
- [Converter and Bridge Models](Converter-and-Bridge-Models)
- [Multirate Simulation](Multirate-Simulation)
- [C++ Export](Cpp-Export)

## Project links

- [Examples](https://github.com/lonaparte/PESLite/tree/main/examples)
- [GitHub repository](https://github.com/lonaparte/PESLite)
- [PyPI](https://pypi.org/project/peslite/)
- [Issue tracker](https://github.com/lonaparte/PESLite/issues)

The root README is intentionally a short introduction and five-minute quick start. Detailed user,
configuration and architecture documentation belongs in this wiki.
