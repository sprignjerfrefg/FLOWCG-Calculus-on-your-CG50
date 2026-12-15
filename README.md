<div align="center">

# FlowCG

**Symbolic mathematics for the Casio fx-CG50**

[![Stars](https://img.shields.io/github/stars/sprignjerfrefg/FLOWCG)](https://github.com/sprignjerfrefg/FLOWCG/stargazers)
[![Forks](https://img.shields.io/github/forks/sprignjerfrefg/FLOWCG)](https://github.com/sprignjerfrefg/FLOWCG/forks)
[![Issues](https://img.shields.io/github/issues/sprignjerfrefg/FLOWCG)](https://github.com/sprignjerfrefg/FLOWCG/issues)

[Academic report](FlowCG_Academic_Project_Report.pdf) · [Report an issue](https://github.com/sprignjerfrefg/FLOWCG/issues/new)

</div>

## Overview

FlowCG is an independent, AI-assisted calculator software project aiming to bring offline symbolic mathematics and template-driven problem solving to the Casio fx-CG50.

**Status:** Development project. This repository currently hosts documentation; source and installer are not yet available here.

## Project scope

- Template-based calculus and algebra input
- Limits, derivatives and integrals
- Factoring and tangent/normal line workflows
- Step-by-step explanations where supported

These are project goals, not a verified inventory of the current binary.

## Installation

Once an authentic `FlowCG.g3a` is available, connect the fx-CG50 via USB, select USB Flash, copy the add-in to the root of the calculator drive, safely eject, and open FlowCG from MENU.

## Example

A factoring limit such as `(x² − 16)/(x − 4)` as x approaches 4 has the exact mathematical answer 8. The intended workflow is to select a limit template, enter the expression and approach value, and inspect the solution.

## Development and compatibility

The target is the fx-CG50 using native C/C++ with fxSDK and gint. Build commands will be documented against the original source once it is uploaded. Compatibility with other calculators, including the fx-CG100, is not established.

## Roadmap

- [ ] Import original source, dependencies and installer
- [ ] Document reproducible builds and licensing
- [ ] Publish authentic interface screenshots
- [ ] Verify mathematical results and physical calculator operation
- [ ] Expand regression tests and contributor documentation

## Academic project report

[Read the FlowCG Academic Project Report (PDF)](FlowCG_Academic_Project_Report.pdf).

The report outlines the project motivation, technical approach, development iterations, individual contribution, and future work.

## Credits and licensing

Inspired by [FlowCE](https://github.com/tommyb3ll/FlowCE) by its original developer, tommyb3ll. FlowCG development has been AI-assisted. No affiliation with Casio or FlowCE is implied.

Source licensing is pending review of the original project and its dependencies. Public visibility does not itself grant an open-source license.

## Testing status

Physical hardware validation, installer integrity and reproducible compilation have not been verified for the repository.
