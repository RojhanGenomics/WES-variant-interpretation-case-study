# WES Variant Interpretation Case Study

## Overview
This repository presents a complete **Whole Exome Sequencing (WES) variant interpretation workflow** for rare disease genomics. It demonstrates professional skills in:

- Variant filtering and prioritization
- ACMG/AMP variant classification
- Candidate gene evaluation
- Phenotype–genotype correlation
- Clinical genomics reporting

> Designed as a portfolio project for bioinformatics, clinical genomics, and medical genetics positions.

---

## Figures

### Complete WES Workflow
![WES Workflow](figures/WES_image.png)

*This figure illustrates the complete variant filtering pipeline, ACMG/AMP classification framework, and candidate gene interaction network.*

---

## Case 1: Neurodevelopmental Disorder (SCN2A)

### Clinical Presentation
- Developmental delay
- Hypotonia
- Seizure episodes
- Speech impairment

**Inheritance:** Autosomal dominant *de novo* mutation

### Candidate Variant
| Gene | Variant | Transcript | Zygosity | ACMG Class |
|------|---------|------------|----------|-------------|
| SCN2A | c.4765A>G (p.Asn1589Ser) | NM_001040143 | Heterozygous | Likely Pathogenic |

### ACMG Evidence Table
| Gene | Variant | ACMG Code | Evidence | Strength |
|------|---------|-----------|----------|----------|
| SCN2A | c.4765A>G | PM2 | Absent from population databases | Moderate |
| SCN2A | c.4765A>G | PP3 | Computational prediction supports deleterious effect | Supporting |
| SCN2A | c.4765A>G | PP4 | Phenotype highly specific for disease | Supporting |
| SCN2A | c.4765A>G | PS2 | Confirmed *de novo* mutation | Strong |

**Final Classification:** Likely Pathogenic

---

## Case 2: Connective Tissue Disorder (FBN1)

### Clinical Presentation (8-year-old male)
- Tall stature
- Arachnodactyly
- Aortic root dilation (echocardiography-confirmed)

**Suspected disorder:** Marfan syndrome

### Candidate Variant
| Gene | Variant | Zygosity | ACMG Class |
|------|---------|----------|-------------|
| FBN1 | c.3413G>A (p.Arg1138His) | Heterozygous | Pathogenic |

### ACMG Evidence
| Evidence | Code | Strength |
|----------|------|----------|
| Functional studies show impaired fibrillin-1 secretion | PS3 | Strong |
| Absent in gnomAD | PM2 | Moderate |
| Deleterious by PolyPhen-2, SIFT, REVEL | PP3 | Supporting |

**Final Classification:** Pathogenic

---

## Variant Filtering Strategy

| Step | Criteria |
|------|----------|
| Quality Filter | DP > 10, GQ > 20 |
| Frequency Filter | gnomAD AF < 0.01 |
| Functional Impact | Missense, nonsense, splice-site, frameshift |
| Clinical Evidence | ClinVar / OMIM |
| Phenotype Match | HPO-driven prioritization |
| Inheritance Model | De novo / recessive / compound heterozygous |

---

## Tools & Databases

### Bioinformatics Tools
- ANNOVAR
- VEP (Variant Effect Predictor)
- IGV
- Exomiser
- bcftools, samtools
- GATK, BWA-MEM

### Databases
- ClinVar
- OMIM
- gnomAD
- HGMD
- dbSNP
