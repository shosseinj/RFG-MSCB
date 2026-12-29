Cross-Level Residual Frequency-Guided Multi-Scale Refinement
with a ConvNeXt Encoder for Polyp Segmentation
==========================================================

Research manuscript (RFG-MSCB)

This repository contains the paper source, figures and bibliography.
For the related segmentation experiments, training protocol and dataset
evaluations, see https://github.com/shosseinj/Convnext-unet.

Reading and building the manuscript
-----------------------------------

Open manuscript.pdf for the compiled draft. The editable source is
manuscript.tex. Figure files are under media/ and citation records
are in references.bib.

From the repository root, use a TeX installation with XeLaTeX and BibTeX.

    xelatex manuscript.tex
    bibtex manuscript
    xelatex manuscript.tex
    xelatex manuscript.tex

On Windows, MiKTeX and the VS Code LaTeX Workshop extension can run
the same toolchain. Check manuscript.log for unresolved references and
overfull tables after editing the paper.

Revision notes
--------------

EQUATION_AUDIT.md and EXPERIMENTS_AUDIT.md record checks on the methods
and evaluation. REFERENCE_AUDIT.md covers citations. Review outstanding
items against the current source before quoting a result from the draft.
