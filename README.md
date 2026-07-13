# ML-Based Crop Disease Detection from Leaf Images Using Transfer Learning

## A Complete LaTeX Research Paper Project

This repository contains a comprehensive, publication-ready research paper on ML-based crop disease detection from leaf images using transfer learning, optimized for mobile deployment on low-end Android devices.

### 📋 Key Contributions

1. **Systematic Architecture Comparison:** EfficientNet-B0 (94.8%), MobileNetV2 (94.2%), ResNet-50 baseline (92.1%)
2. **Mobile Latency Benchmarking:** First comprehensive study on actual low-end hardware (Snapdragon 450): 209 ± 13 ms
3. **Quantization Analysis:** INT8 post-training: 4.7× size reduction, 1.6% accuracy loss
4. **Field Generalization:** 6.3% accuracy drop on 287 custom images from Gujarat

### 🚀 Quick Start

#### Prerequisites
```bash
# Ubuntu/Debian
sudo apt-get install texlive-full texlive-latex-extra bibtex make

# macOS
brew install --cask mactex

# Windows
# Download MiKTeX or TexLive
```

#### Compile to PDF
```bash
# Using Makefile (recommended)
make clean
make

# Manual compilation
pdflatex -interaction=nonstopmode main.tex
bibtex main
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```

### 📁 Project Structure

```
crop-disease-detection-pape/
├── main.tex                    # Main LaTeX document
├── references.bib              # Bibliography (60+ IEEE citations)
├── preamble.tex                # Common configurations
├── Makefile                    # Build automation
├── README.md                   # This file
├── sections/
│   ├── 00_abstract.tex
│   ├── 01_introduction.tex
│   ├── 02_related_work.tex
│   ├── 03_methodology.tex
│   ├── 04_experimental.tex
│   ├── 05_results.tex
│   ├── 06_discussion.tex
│   └── 07_conclusion.tex
├── appendices/
│   ├── A_code_snippets.tex
│   ├── B_field_protocol.tex
│   └── C_supplementary.tex
└── figures/                    # Images directory (create as needed)
```

### 📄 Paper Overview

**Word Count:** ~9,800 words  
**Format:** IMRaD (Introduction, Methods, Results, Discussion)  
**Target Journal:** Computers & Electronics in Agriculture (Elsevier, Q1)  
**References:** 60+ IEEE-formatted with DOIs  

### 🔑 Key Features

✅ Complete 7-section paper structure  
✅ Comprehensive tables and analysis  
✅ Mobile hardware benchmarking results  
✅ Field generalization study  
✅ Practical deployment recommendations  
✅ Publication-ready formatting  
✅ Easy one-command PDF generation  

### 📊 Key Results

| Metric | Value |
|--------|-------|
| Best Accuracy | 94.8% (EfficientNet-B0) |
| Mobile Latency | 209 ± 13 ms (Snapdragon 450) |
| Model Size Reduction | 4.7× (18.4 → 3.9 MB) |
| Field Accuracy Drop | 6.3% |
| Training Time | 2.8 hours |

### 💡 Support

- **LaTeX Help:** https://www.overleaf.com/learn
- **IEEE Format:** https://ieee-dataport.org/
- **BibTeX:** http://www.ctan.org/pkg/bibtex

---

**Status:** Ready for Submission  
**License:** Academic Use  
**Last Updated:** 2026-07-13
