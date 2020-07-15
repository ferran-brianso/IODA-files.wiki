# Aplicació al data set de breast.TCGA (del paquet mixomics) del concepte d'expansió amb info biològica

veure link [https://mixomicsteam.github.io/Bookdown/diablo.html](https://mixomicsteam.github.io/Bookdown/diablo.html) a mixomics on explica el data set.

"This data set is a small subset of the full data set from The Cancer Genome Atlas that can be analysed with the DIABLO framework. It contains the expression or abundance of three matching omics data sets: mRNA, miRNA and proteomics for 150 breast cancer samples (Basal, Her2, Luminal A) in the training set, and 70 samples in the test set. The test set is missing the proteomics data set."

Simplement carreguem el paquet miXomics i el data set:
`library(mixOmics)`
`data("breast.TCGA")`

Un cop carregades i revisades les dades, tenim 200 gens i 142 prots per a les mateixes 150 mostres.
Per afegir info biològica als gens no hi ha problema, ja que podem utilitzar la funció `annFUN.org` del paquet `topGO` per mapejar a GO terms a partir dels gene symbols. El problema però és amb les proteïnes, que hem de linkar primer a gens (o buscar anotació directa d'aquestes a GO a les BBDD).
**Problema: No identifico quins IDs són els de les prots del data set.**