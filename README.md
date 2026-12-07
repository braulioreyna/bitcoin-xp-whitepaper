# Bitcoin.xp
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24914593.svg)](https://doi.org/10.5281/zenodo.24914593)

### A Multi-View Architecture for Bitcoin's Post-Quantum Transition

**Author:** Braulio Reyna  
**Version:** 1.0  
**Date:** December 7, 2026

*One blockchain. One consensus. Multiple visions.*

## Overview

Bitcoin.xp is a proposed multi-view blockchain architecture designed to accommodate competing ownership policies during Bitcoin's post-quantum transition within a shared blockchain and unified consensus protocol.

Rather than forcing agreement on disputed ownership policies, Bitcoin.xp seeks to establish deterministic rules for their coexistence while preserving shared infrastructure and minimizing architectural changes.

Its guiding principle is **consensus on coexistence, not necessarily consensus on ownership.**

## Whitepaper

- [Read the whitepaper (PDF)](bitcoin_xp_whitepaper.pdf)
- [LaTeX source](main.tex)
- [References](references.bib)

## Building from Source

Requirements:

- TeX Live
- Biber
- Inkscape
- Latexmk

Compile the manuscript using:

    latexmk -pdf -shell-escape main.tex

Alternatively, import the repository into Overleaf and compile using pdfLaTeX.

## Status

Bitcoin.xp is currently a conceptual architectural proposal. Its technical feasibility, security properties, and backward compatibility remain subject to implementation, testing, and independent review.

A proof-of-concept implementation is planned and will be maintained in a separate repository.

## Discussion

Technical feedback, constructive criticism, and independent review are welcome through GitHub Issues.

## Citation

Reyna, B. (2026). *Bitcoin.xp: A Multi-View Architecture for Bitcoin's Post-Quantum Transition*. Version 1.0.
https://doi.org/10.5281/zenodo.24914593

## License

Copyright © 2026 Braulio Reyna.

This work is licensed under the
[Creative Commons Attribution 4.0 International License](LICENSE).

## Contact

Braulio Reyna  
[braulio.reyna.ai@gmail.com](mailto:braulio.reyna.ai@gmail.com)
