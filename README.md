# Open-Source Off-the-Shelf Ion Exchange Membrane

> **Low-Cost Heterogeneous Ion Exchange Membrane Formed from Off-the-Shelf Precursors and Manufacturing Process Thereof** (title of the pending US patent application)

[![License: CERN-OHL-S-2.0](https://img.shields.io/badge/License-CERN--OHL--S--2.0-blue.svg)](https://ohwr.org/cern_ohl_s_v2.txt)
[![Docs License: CC BY-SA 4.0](https://img.shields.io/badge/Docs%20License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Stars](https://img.shields.io/github/stars/Rowow-LLC/Open-sourced-off-the-shelf-ion-exchange-membrane?style=social)](https://github.com/Rowow-LLC/Open-sourced-off-the-shelf-ion-exchange-membrane/stargazers)
[![Forks](https://img.shields.io/github/forks/Rowow-LLC/Open-sourced-off-the-shelf-ion-exchange-membrane?style=social)](https://github.com/Rowow-LLC/Open-sourced-off-the-shelf-ion-exchange-membrane/network/members)

**[🌐 rowow.net](https://rowow.net) · [▶️ YouTube](https://www.youtube.com/@Rowow) · [❤️ Patreon](https://www.patreon.com/c/rowow) · [💛 GoFundMe](https://www.gofundme.com/f/rowow) · [💬 Discord](https://discord.gg/e7CmU2ekky)**

---

## What Is This?

This repository contains the **open-source design, process documentation, and filed patent application (pending, not granted)** for a heterogeneous ion exchange membrane that can be fabricated using inexpensive, off-the-shelf precursors. No specialized suppliers or industrial equipment are required.

Ion exchange membranes are a critical component in electrochemical systems used for:
- Precious metal recovery and rare earth element concentration
- Water purification and desalination
- Electroplating and electrorefining
- Fuel cells and flow batteries

Commercially available perfluorinated membranes can cost hundreds of dollars per square meter. **This open-source design dramatically lowers that barrier**, making advanced electrochemistry accessible to small labs, startups, researchers, and DIY builders worldwide.

This project is part of [Rowow LLC](https://rowow.net)'s mission to build a fully domestic, closed-loop electrochemical precious metal recovery industry — one that is eco-sustainable, competitive, and accessible.

---

## Why This Matters

The United States currently has very limited domestic capacity for critical minerals and platinum group metals. Most of the world's rare earth extraction and processing is concentrated in Asia and Africa. Our approach aims to change that by:

- 🏭 **Enabling local production** — all precursors are available domestically
- ♻️ **Reducing environmental impact** — closed-loop systems minimize chemical waste
- 💰 **Lowering the cost barrier** — from hundreds of dollars per sq/m to a few dollars
- 🔬 **Empowering the open-source community** — anyone can build, test, and improve this

> *"Everyone wants to change the world but no one wants to try."*
> — Robert Karas, Founder & Owner, Rowow LLC

---

## Independent Replications

At least four builders outside Rowow LLC have made this membrane from the published recipe on camera and run it in an electrolysis cell (the fourth from materials supplied by Rowow LLC), with acid forming on the anode side and base on the cathode side as a cation exchange membrane should behave:

| Published | Builder | Evidence |
|-----------|---------|----------|
| 2026-03-22 | PushingButtons | [Replication and test video](https://www.youtube.com/watch?v=-_kMtNR8-Ck), plus follow-ups on a [3D printed test cell](https://www.youtube.com/watch?v=vHhBwo5S-PU) and [neodymium concentration](https://www.youtube.com/watch?v=TID-_3gld_k) |
| 2026-05-09 | Neptunium | [Build and test video](https://www.youtube.com/watch?v=ZRBlKU7zKr8) |
| 2026-06-03 | NightHawkInLight | [Build and applications video](https://www.youtube.com/watch?v=eq7fR9ISuCw), cation and anion membranes, covered by [Hackaday](https://hackaday.com/2026/06/05/using-electrolysis-for-more-than-just-generating-hydrogen/) |
| 2026-11-21 | Hyperspace Pirate | [Build and sodium sulfate splitting video](https://www.youtube.com/watch?v=7usi1Il5qCI), made from materials supplied by Rowow LLC, used to regenerate acid and base for CO2 capture, plus a follow-up with a [thinner brushed membrane making potassium hydroxide](https://www.youtube.com/watch?v=Cp9Lg92BAzI) |

None of these builds published ion exchange capacity, area resistance, or permselectivity; those measurements are still open. Full details, method notes and video timestamps are in [BUILDS.md](BUILDS.md), and the same records are in [data/replications.csv](data/replications.csv). Built one yourself? [File a Build Report](../../issues/new?template=build-report.yml), including failures.

---

## Repository Contents

| File | Description |
|------|-------------|
| `Ion-Exchange-Membrane-Diagram.pdf` | Visual diagram of the membrane structure and ion transport mechanism |
| `Ion-Exchange-Membrane-Diagram.txt` | Plain-text version of the membrane diagram description |
| `Ionic-Film-Manufacturing-Process-Flowchart.docx` | Step-by-step manufacturing process flow chart |
| `Ionic-Film-Manufacturing-Process-Flowchart.txt` | Plain-text version of the manufacturing process flowchart |
| `Patent.pdf` | The membrane patent application as filed (PDF) |
| `Patent.txt` | Plain-text version of the patent application |
| `Patent-Application.docx` | Editable patent application document |
| `docs/` | Documentation site (build guide, safety, FAQ) published via GitHub Pages |
| `data/` | Community characterization dataset, replication records (`replications.csv`) and measurement protocol |
| `BUILDS.md` | Public log of documented community replications (at least 4) |
| `CONTRIBUTING.md` | How to contribute builds, data, and improvements |
| `LICENSE` | CERN-OHL-S v2, the CERN Open Hardware Licence (Strongly Reciprocal), open source with share-alike |
| `LICENSE-docs` | CC BY-SA 4.0 notice for the documentation files (this README, `BUILDS.md`, `CONTRIBUTING.md`, `docs/` and `data/README.md`) |

---

## How to Build the Membrane

The fastest way to get started is the **[Build Guide](docs/build-guide.md)**, with full materials, process, and tuning notes. Read the **[Safety guide](docs/safety.md)** before working with solvents or resin dust.

Full step-by-step video guides are available on the [Rowow YouTube channel](https://www.youtube.com/@Rowow):

- 📹 [**How to make CATION exchange membrane CHEAP AND EASY (less than 2 minutes)**](https://www.youtube.com/watch?v=40wbNGVR3Xw)
- 📹 [**How to build your own electrolysis cells for cheap**](https://www.youtube.com/watch?v=vx_uQVsYAuo)
- 📹 [**Weekly Q&A about salt electro mining and ion exchange membrane projects**](https://www.youtube.com/watch?v=-6g77eY3bTg&list=PLJf6BEaK_ZAELmS1solVr-t8I7BjS-M7n)

For the full manufacturing process, refer to the **[Build Guide](docs/build-guide.md)** and `Ionic-Film-Manufacturing-Process-Flowchart.docx` in this repository.

### Materials Overview

All precursors are off-the-shelf and commercially available. Refer to the **[Build Guide](docs/build-guide.md)** and the patent application files for exact formulations, concentrations, and sourcing guidance. No specialized suppliers or industrial equipment are required to replicate this membrane.

---

## Related Technology

This membrane is designed to work within Rowow LLC's broader **closed-loop electrochemical precious metal recovery system**, which can:

- Process raw soil, e-waste, and industrial waste
- Recover precious metals and rare earth elements
- Continuously regenerate acids into a clean output stream
- Remediate heavy metals while producing high-value products

Learn more at **[rowow.net](https://rowow.net)**.

---

## Support This Research

This is open-source research conducted by a small, independent team based in Florida, USA. If this work is useful to you, please consider supporting continued development:

- ❤️ **[Become a Patron on Patreon](https://www.patreon.com/c/rowow)** — get exclusive updates, behind-the-scenes content, and early research previews
- 💛 **[Support on GoFundMe](https://www.gofundme.com/f/rowow)** — every contribution helps fund equipment, testing, and open-source documentation
- **[Sponsor on GitHub](https://github.com/sponsors/RobertRowow)** — zero-fee recurring support, tiers from $5
- **[Buy a coffee on Ko-fi](https://ko-fi.com/rowow)** — one-time or monthly, goes straight to lab consumables
- 💬 **[Join our Discord](https://discord.gg/e7CmU2ekky)** — connect with the community, ask questions, and share builds
- ⭐ **Star this repository** to help others discover it
- 🍴 **Fork and build** — share your results with the community

---

## Contributing

We welcome contributions from the community! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on how to share builds, results, improvements, and feedback.

---

## License

The hardware and design files are released under the [CERN-OHL-S v2](LICENSE) license, the CERN Open Hardware Licence (Strongly Reciprocal). This covers everything in the repository except the documentation listed below, including the membrane diagram and the manufacturing process flowchart. You are free to use, make, sell, and improve them, including for commercial purposes, as long as you pass on the full design source of anything you build under the same license.

The documentation is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), the Creative Commons Attribution-ShareAlike 4.0 International License (notice in [LICENSE-docs](LICENSE-docs)). It covers this README, `BUILDS.md`, `CONTRIBUTING.md`, the `docs/` folder and `data/README.md`. You may share and adapt the documentation, including commercially, as long as you credit Rowow LLC, link to the license, say what you changed, and release your adaptations under the same license.

The membrane is also the subject of a pending United States patent application. Rowow LLC has proposed releasing it under a draft Open Technology Charter and a draft Patent Non-Assertion Pledge. Both are pending; neither has been adopted, and neither is in force yet.

---

## About Rowow LLC

[Rowow LLC](https://rowow.net) is a Florida-based company developing open-source electrochemical technology for precious metal recovery, critical mineral supply chain development, and environmental remediation.

| | |
|---|---|
| 🌐 Website | [rowow.net](https://rowow.net) |
| ▶️ YouTube | [@Rowow](https://www.youtube.com/@Rowow) |
| 🐙 GitHub | [Rowow-LLC](https://github.com/Rowow-LLC) |
| ❤️ Patreon | [patreon.com/c/rowow](https://www.patreon.com/c/rowow) |
| 💬 Discord | [discord.gg/e7CmU2ekky](https://discord.gg/e7CmU2ekky) |
