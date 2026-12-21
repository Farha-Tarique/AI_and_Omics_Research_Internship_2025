# R for omics: internship exercises (2025)

![status](https://img.shields.io/badge/status-training%20exercises-lightgrey)
![R](https://img.shields.io/badge/R-Bioconductor-276DC3?logo=r)
![data](https://img.shields.io/badge/GEO-GSE156451-lightgrey)

These are assignment scripts, notes, data and results from the AI and Omics Research Internship 2025 course: R basics, project organisation, interpreting differential-expression results, and a full expression-analysis exercise (QC → normalisation → filtering → DE → plots) on a public colorectal cancer dataset (GEO GSE156451). This is coursework. It is kept as a learning record and is not a reusable pipeline.

Course material: https://github.com/AI-Biotechnology-Bioinformatics/AI_and_Omics_Research_Internship_2025 · lecture recording linked in `Class_notes.Rmd`.

---

## 1. Contents by assignment

| File | Assignment | Topic (from the script header) |
|---|---|---|
| `class_Ib.R` | Module I-b | working directory, RStudio project, folder structure |
| `CLass Ic.R` | Module I-c | control flow practice (`if`, `if…else`) on clinical values |
| `Class_2.R` | Assignment 2 | classifying DEGs by log2FC and padj (`Raw_data/DEGs_Data_1.csv`, `DEGs_Data_2.csv`) |
| `class_3B.R` | Assignment 3B | QC before/after normalisation, outlier arrays (arrayQualityMetrics), low-intensity filtering, group labels; uses GSE156451 (GEOquery + raw counts, DESeq2 VST) |
| `Class_3C.R` | Assignment 3C | probe → gene mapping (AnnotationDbi), duplicates, limma DE, volcano plot, top-25 heatmap |
| `Class_notes.Rmd` | notes | R basics, project setup, importing data |

---

## 2. Repository structure

```
AI_and_Omics_Research_Internship_2025/
├── class_Ib.R  CLass Ic.R  Class_2.R  class_3B.R  Class_3C.R  Class_notes.Rmd
├── Raw_data/   GSE156451_raw_counts_GRCh38.p13_NCBI.tsv, Human.GRCh38.p13.annot.tsv,
│               DEGs_Data_1.csv, DEGs_Data_2.csv, Metadata.csv, patient_info.csv
└── Results/    PCA, sample-distance heatmap, box / density / MA / mean-SD plots (PNG, PDF, SVG),
                arrayQualityMetrics report (index.html + css/js)
```

---

## 3. Requirements and usage

R with GEOquery, DESeq2, arrayQualityMetrics, limma, AnnotationDbi, ggplot2, pheatmap. `[TODO: R and package versions]`
Open the project in RStudio, set the working directory to the repository root and run each script line by line. Some scripts contain Windows paths from the course machine (`C:/Users/...`); change them first.

---

## 4. Notes and limitations

- **Assay mismatch:** GSE156451 is RNA-seq, while Assignments 3B/3C were written for microarrays (arrayQualityMetrics, probe IDs). `class_3B.R` adapts them with DESeq2 VST on counts. `Class_3C.R`'s probe-mapping steps do not apply to this dataset as written. `[Verify which data 3C was run on]`
- `Raw_data/Metadata.csv` and `patient_info.csv` are small practice tables for the R-basics module (toy records: name/height/age; patient ID/age/diagnosis/BMI) for the R-basics module, not GSE156451 sample metadata.
- Outputs have short names (`hm`, `ma`, `msd`, `out box`). Their meaning is given in the scripts.

---

## 5. Credits and license

Course: AI and Omics Research Internship 2025 (AI-Biotechnology-Bioinformatics). Exercises © the course organisers. Solutions by Farha Tarique.
Data: GEO GSE156451 (Li et al. 2021, *Nat Commun* 12:6407 `[Verify]`).
License: `[TODO: check whether the course allows redistribution of the assignment text; add a LICENSE for your own code]`

---

*The previous version of this README is preserved verbatim in [`docs/README_previous.md`](docs/README_previous.md). It names the repository owner as `captainbioinfo` and contains a stray `:contentReference[oaicite:0]{index=0}` tag, both copy-paste leftovers.*
