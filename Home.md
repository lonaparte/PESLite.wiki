<!-- Generated from PESLite/docs; do not edit this Wiki page directly. -->

# PESLite

PESLite is an open-source, lightweight, multirate, and extensible power electronics simulator in
Python. It is designed for time-domain studies of power-electronic converters and converter-based
systems, combining switching and averaged models, sampled control, event-driven operation
and flexible numerical integration across multiple time scales.

> This documentation describes the current development version on the `main` branch. For released
> versions and changes, see [GitHub Releases](https://github.com/lonaparte/PESLite/releases) and
> the [changelog](https://github.com/lonaparte/PESLite/blob/main/CHANGELOG.md).

PESLite supports:

- converter networks described by readable YAML simulation files;
- switching, PWM-period-averaged and ideal averaged bridge models;
- grid-following and grid-forming control;
- fixed-step, adaptive and multirate integration;
- ADC and PWM periods, sampled control, protection and energy accounting;
- events and continuation from saved states;
- export as a standalone C++17 simulator.

The power circuit uses SI units. Controller quantities ending in `_pu` use each converter's own
per-unit base.

## Installation

```bash
pip install peslite
```

PESLite requires Python 3.10.1 or newer.

## Quick start

Run a bundled example:

```bash
peslite gfl-example
```

To run a file named `case.pes` in the current directory:

```bash
peslite case.pes
```

Results are written to `output/<case-name>/`; these commands use `output/gfl-example/` and
`output/case/`, respectively.

See [Getting Started](Getting-Started) to create a case and inspect its results.

## Documentation

- [Getting Started](Getting-Started)
- [Project Workspace](Project-Workspace)
- [Simulation Files](Simulation-Files)
- [Events Timeline](Events-Timeline)
- [Output and Results](Output-and-Results)
- [Solvers](Solvers)
- [Multirate Simulation](Multirate-Simulation)
- [Passive Network Components](Passive-Network-Components)
- [Electrical Sources](Electrical-Sources)
- [Bridge and PWM](Bridge-and-PWM)
- [Voltage-Source Converters](Voltage-Source-Converters)
- [DC converters and WPT](DC-Converters-and-WPT)
- [Black-box Models](Black-Box-Models)
- [Architecture](Architecture)
- [Plotting](Plotting)
- [Online Stability Analysis](Online-Stability-Analysis)
- [Extending PESLite](Extending-PESLite)
- [C++ Export](Cpp-Export)
- [Imperix ELF Export (Experimental)](Imperix-Export)
- [CLI Reference](CLI-Reference)
- [Examples](Examples)
- [FAQ](FAQ)

## Project links

- [Examples](https://github.com/lonaparte/PESLite/tree/main/examples)
- [GitHub repository](https://github.com/lonaparte/PESLite)
- [PyPI](https://pypi.org/project/peslite/)
- [Issue tracker](https://github.com/lonaparte/PESLite/issues)
