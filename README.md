# Thesis LaTeX Project

## Overview
This repository contains the LaTeX source files for the thesis on "Investigation and Simulation in Cadence Analog Artist of the Architecture of the Control and Readout Electronics for a 1-Million Spin-Qubit Quantum Processor in 22 nm FDSOI CMOS".

## Structure
- `thesis.tex` - Main LaTeX document that includes all chapters
- `chapters/` - Directory containing all chapter files
  - `chapter1_introduction.tex` - Introduction chapter
  - `chapter2_background.tex` - Background chapter
  - `chapter3_literature.tex` - Literature Review chapter
  - `chapter4_methodology.tex` - Methodology chapter
  - `chapter5_design.tex` - Design and Simulation chapter
  - `chapter6_results.tex` - Results and Analysis chapter
  - `chapter7_discussion.tex` - Discussion chapter
  - `chapter8_conclusion.tex` - Conclusion chapter
  - `references.tex` - Bibliography
  - `appendices.tex` - Appendices
- `Thesis_Proposal.pdf` - Original thesis proposal

## Compilation

### Requirements
- LaTeX distribution (TeX Live, MiKTeX, or MacTeX)
- Required packages (should be available in most distributions):
  - amsmath, amsfonts, amssymb
  - graphicx
  - hyperref
  - cite
  - listings
  - xcolor
  - geometry
  - float
  - caption
  - subcaption
  - booktabs
  - siunitx

### Compilation Commands

To compile the thesis:

```bash
pdflatex thesis.tex
bibtex thesis  # If using .bib file instead of thebibliography
pdflatex thesis.tex
pdflatex thesis.tex  # Run twice for proper cross-references
```

Or use a build script:

```bash
latexmk -pdf thesis.tex
```

## Document Structure

The thesis includes:
1. **Abstract** - Summary of the research
2. **Table of Contents** - Automatically generated
3. **List of Figures** - Automatically generated
4. **List of Tables** - Automatically generated
5. **Chapter 1: Introduction** - Motivation, problem statement, objectives
6. **Chapter 2: Background** - Quantum computing, spin qubits, cryogenic CMOS
7. **Chapter 3: Literature Review** - Existing architectures and implementations
8. **Chapter 4: Methodology** - Simulation framework and approach
9. **Chapter 5: Design and Simulation** - Circuit designs and architecture
10. **Chapter 6: Results and Analysis** - Simulation results and performance analysis
11. **Chapter 7: Discussion** - Trade-offs and design guidelines
12. **Chapter 8: Conclusion** - Summary and future work
13. **References** - Bibliography
14. **Appendices** - Additional schematics, parameters, and results

## Customization

- Update the title, author, and date in the preamble
- Add your content to each chapter section
- Add figures using `\includegraphics` in the appropriate sections
- Add tables using `table` environment
- Expand the bibliography as you add more references

## Notes

- The document uses the `report` class, suitable for thesis documents
- Hyperlinks are enabled with colored links
- Code listings are configured for SPICE/Cadence syntax
- SI units package is included for proper unit formatting
- Page margins are set to 1 inch

