## Data
For the guide designs, I suggest you start straight from the TCGA maf files. 
> https://portal.gdc.cancer.gov/repository?filters=%7B%22op%22%3A%22and%22%2C%22content%22%3A%5B%7B%22op%22%3A%22in%22%2C%22content%22%3A%7B%22field%22%3A%22files.access%22%2C%22value%22%3A%5B%22open%22%5D%7D%7D%2C%7B%22op%22%3A%22in%22%2C%22content%22%3A%7B%22field%22%3A%22files.data_category%22%2C%22value%22%3A%5B%22simple%20nucleotide%20variation%22%5D%7D%7D%5D%7D

## Software
RNA Structure Prediction Tool (mfold) 
> http://www.unafold.org/mfold/software/download-mfold.php

[Finding GC Content](https://support.snapgene.com/hc/en-us/articles/10383813095700-Show-a-Plot-of-GC-Content)

## Papers
[CRISPR–Cas9 gRNA efficiency prediction: an overview of predictive tools and the role of deep learning](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9023298/)

[Enhancing CRISPR-Cas9 gRNA efficiency prediction by data integration and deep learning](https://www.nature.com/articles/s41467-021-23576-0)

[A machine learning approach to identify the importance of novel features for CRISPR/Cas9 activity prediction](https://www.mdpi.com/2218-273X/12/8/1123)

[CRISPR/Cas9 gRNA activity depends on free energy changes and on the target PAM context](https://www.nature.com/articles/s41467-022-30515-0)

"I mentioned last time that you might want to take mRNA secondary structure into consideration (to prioritize mutations). Here is some evidence that it could play a role." - Jasmin
[Intact RNA structurome reveals mRNA structure-mediated regulation of miRNA cleavage in vivo](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7470952/)


## Winter Semester Research
Factors Affecting gRNA Efficiency (non-exhaustive)
- Favourable (increases efficiency)
  - Low melting temperature in middle of sequence
  - 19-20 bps long (anything more is inefficient and anything higher increases specificity but lowers efficiency
  - Optimal free energy
  - GC content between 40-60% (any more or less is inefficient)
  - Include as many A’s as possible (especially in middle of sequence)

- Unfavourable (decreases efficiency)
  - Lower self-folding free energy
  - Triplets (ex.: AAA or UUU) since they cause slippage and lower binding affinity
  - Repeats (ex: AGAGAGA) since they cause slippage and lower binding affinity 
  - GGGG tetrad → results in hairpin loop
  - U’s in the seed region (3’ end of gRNA target sequence / upstream of PAM)

[List of useful bio python libraries](https://docs.google.com/document/d/1fVbfN1KPCuSS0somB7ZAgOsWQLwItM0muRn-RHVeKMo/edit#heading=h.4dy7shukcmjo)