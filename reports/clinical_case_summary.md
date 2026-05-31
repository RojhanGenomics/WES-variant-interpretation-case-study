# Clinical Genomics Case Report

## Abstract

Whole Exome Sequencing (WES) was performed for two independent pediatric cases:

- **Case 1:** Developmental delay, hypotonia, epilepsy, speech impairment
- **Case 2:** Tall stature, arachnodactyly, aortic root dilation

Variant prioritization identified a heterozygous missense variant in **SCN2A** (Likely Pathogenic) and another in **FBN1** (Pathogenic), demonstrating the diagnostic utility of WES in rare genetic disorders.

---

## Case 1: Neurodevelopmental Disorder (SCN2A)

### Patient Presentation
- Age: Pediatric
- Symptoms: Developmental delay, hypotonia, seizure episodes, speech impairment
- Suspected inheritance: Autosomal dominant *de novo*

### Methods
- **Platform:** Illumina NovaSeq (100X mean coverage, paired-end)
- **Pipeline:** FASTQ → BWA-MEM → GATK → ANNOVAR → ACMG classification → HPO prioritization

### Result
| Field | Value |
|-------|-------|
| Gene | SCN2A |
| Variant | c.4765A>G |
| Protein Change | p.Asn1589Ser |
| Zygosity | Heterozygous |
| Inheritance | De novo |

### ACMG Classification
| Evidence | Code | Strength |
|----------|------|----------|
| Absent from controls | PM2 | Moderate |
| Computational evidence | PP3 | Supporting |
| Phenotype specificity | PP4 | Supporting |
| De novo occurrence | PS2 | Strong |

**Final Classification:** Likely Pathogenic

---

## Case 2: Connective Tissue Disorder (FBN1)

### Patient Presentation
- Age: 8-year-old male
- Symptoms: Tall stature, arachnodactyly, aortic root dilation
- Suspected disorder: Marfan syndrome

### Result
| Field | Value |
|-------|-------|
| Gene | FBN1 |
| Variant | c.3413G>A |
| Protein Change | p.Arg1138His |
| Zygosity | Heterozygous |

### ACMG Classification
| Evidence | Code | Strength |
|----------|------|----------|
| Functional studies (impaired fibrillin-1 secretion) | PS3 | Strong |
| Absent in gnomAD | PM2 | Moderate |
| Deleterious by multiple tools (PolyPhen-2, SIFT, REVEL) | PP3 | Supporting |

**Final Classification:** Pathogenic

---

## Conclusion

Both cases highlight the power of WES combined with ACMG-guided interpretation in diagnosing rare genetic disorders. Case 1 confirms SCN2A-related neurodevelopmental disorder, while Case 2 establishes a molecular diagnosis of Marfan syndrome.

---

## Clinical Management Recommendations

### Case 1 (SCN2A)
- Antiepileptic drug optimization (sodium channel blockers caution)
- Developmental and speech therapy
- Genetic counseling for family

### Case 2 (FBN1)
- Baseline ophthalmological and skeletal evaluation
- Prophylactic beta-blockers or ARBs to slow aortic root progression
- Autosomal dominant inheritance counseling