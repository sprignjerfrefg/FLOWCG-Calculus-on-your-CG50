<div align="center">

# FlowCG

**Symbolic mathematics for the Casio fx-CG50**

[![Stars](https://img.shields.io/github/stars/sprignjerfrefg/FLOWCG)](https://github.com/sprignjerfrefg/FLOWCG/stargazers)
[![Forks](https://img.shields.io/github/forks/sprignjerfrefg/FLOWCG)](https://github.com/sprignjerfrefg/FLOWCG/forks)
[![Issues](https://img.shields.io/github/issues/sprignjerfrefg/FLOWCG)](https://github.com/sprignjerfrefg/FLOWCG/issues)

[![Download FlowCG.g3a](https://img.shields.io/badge/Download-FlowCG.g3a-1677FF?style=for-the-badge&logo=github)](https://github.com/sprignjerfrefg/FLOWCG/raw/refs/heads/main/downloads/FlowCG.g3a)

[Academic report](FlowCG_Academic_Project_Report.pdf) · [Report an issue](https://github.com/sprignjerfrefg/FLOWCG/issues/new)

</div>

## Overview

FlowCG is an independent, AI-assisted calculator software project aiming to bring offline symbolic mathematics and template-driven problem solving to the Casio fx-CG50.

**Status:** Experimental binary distribution for the fx-CG50. The original installer is available below; editable source has not yet been recovered.

## Interface preview

![FlowCG calculus menu and factoring limit template](assets/flowcg-1.1-preview.png)

*Authentic preview from FlowCG 1.1 (earlier development version). The current downloadable build may differ.*

## Project scope

- Template-based calculus and algebra input
- Limits, derivatives and integrals
- Factoring and tangent/normal line workflows
- Step-by-step explanations where supported

These are project goals, not a verified inventory of the current binary.

## Installation

1. [**Download FlowCG.g3a**](https://github.com/sprignjerfrefg/FLOWCG/raw/refs/heads/main/downloads/FlowCG.g3a) (98,660 bytes).
2. Connect your Casio fx-CG50 to your computer with a USB cable.
3. Select **USB Flash** on the calculator.
4. Open the calculator drive in Finder or File Explorer and copy `FlowCG.g3a` to its root (not inside a folder).
5. Safely eject the drive, then disconnect the USB cable.
6. Press **MENU** and select the FlowCG icon.

If the browser displays the file instead of saving it, open [the installer file page](downloads/FlowCG.g3a) and select **Download raw file**. Keep the `.g3a` extension.

### File integrity

The uploaded installer matches the original supplied binary byte for byte. [SHA-256 checksum](downloads/FlowCG.g3a.sha256).

Windows: `certutil -hashfile FlowCG.g3a SHA256`

macOS: `shasum -a 256 FlowCG.g3a`

Linux: `sha256sum FlowCG.g3a`

## Example

A factoring limit such as `(x² − 16)/(x − 4)` as x approaches 4 has the exact mathematical answer 8. The intended workflow is to select a limit template, enter the expression and approach value, and inspect the solution.

## Development and compatibility

The target is the fx-CG50 using native C/C++ with fxSDK and gint. Build commands will be documented against the original source once it is uploaded. Compatibility with other calculators, including the fx-CG100, is not established.

## Roadmap

- [x] Publish original installer and verify its integrity
- [ ] Recover original source and dependencies
- [ ] Document reproducible builds and licensing
- [x] Publish an authentic earlier interface preview
- [ ] Capture current build on a physical fx-CG50
- [ ] Verify mathematical results and physical calculator operation
- [ ] Expand regression tests and contributor documentation

## Academic project report

[Read the FlowCG Academic Project Report (PDF)](FlowCG_Academic_Project_Report.pdf).

The report outlines the project motivation, technical approach, development iterations, individual contribution, and future work.

## Credits and licensing

Inspired by FlowCE for the TI-84 Plus CE; credit goes to its original developer. FlowCG development has been AI-assisted. No affiliation with Casio or FlowCE is implied.

Source licensing is pending review of the original project and its dependencies. Public visibility does not itself grant an open-source license.

## Help improve FlowCG

Own a Casio fx-CG50? Try the experimental installer and share your results. A useful hardware report includes your firmware version, the operation tested, inputs, expected answer and actual result. [Submit feedback](https://github.com/sprignjerfrefg/FLOWCG/issues/new). If you find FlowCG useful, consider starring the repository or sharing it with other calculator enthusiasts.

## Testing status

Installer integrity is verified: the GitHub file is byte-identical to the original supplied installer. Physical hardware validation, compatibility across firmware versions, full mathematical correctness, and reproducible compilation are not independently verified. This is educational experimental software; verify results independently and check exam rules before use.
