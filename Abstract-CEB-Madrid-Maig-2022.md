Pàgina per preparar l'abstract per la [XVIII Edición de la Conferencia Española de Biometría](http://halweb.uc3m.es/cebmadrid/index.html) CEBMadrid 25-27 Mayo 2022

***

# Short talk at XVIII Congreso de Biometría CEBMADRID. May 2022
## _Integrative Analysis of Multi-Omics Data with Addition of Biological Knowledge._ Briansó F, Sánchez-Pla A.
[presentation FBC CEB2022.pdf](https://github.com/ferran-brianso/IODA-files/blob/master/presentation%20FBC%20CEB2022.pdf)
### ABSTRACT: 
Integrative analysis of multiple omics data allows, not only for the combination of heterogeneous data, but also for the combined use of biological data to extract information that could not be unveiled by the separated analysis of each of the original data types [Gomez-Cabrero, 2014]. One common approach to omics integration is using dimension reduction methods, which are also helpful for data visualization [Meng, 2016]. There is however one point that may be improved: the difficulty in interpreting results from the biological point of view [Yamada, 2021]. In the work presented here, biological annotations, such as GO Terms, Gene Sets or custom annotations, are combined with numerical values, such as protein or gene expression, using multiple factor analysis or related techniques, allowing to improve interpretability and providing better biomedical insights. An R package with the methods developed, and a pipeline using the targets package, have been implemented to facilitate reproducibility and application to biomedical research.

***

# Poster presentation at XVIII Congreso de Biometría CEBMADRID. May 2022
## _An R pipeline using the “targets” package for Multi-Omics Integrative Analyses._ Briansó F, Sánchez-Pla A.
[poster_CEB2022.pdf](https://github.com/ferran-brianso/IODA-files/blob/master/poster_CEB2022.pdf)

![poster CEB2022](https://github.com/ferran-brianso/IODA-files/blob/master/poster_mini.png)

### ABSTRACT: 
Integrative analysis of multiple omics data allows, not only for the combination of heterogeneous data, but also for the combined use of biological data to extract information that could not be unveiled by the separated analysis of each of the original data types [Gomez-Cabrero, 2014]. One common approach to omics integration is using dimension reduction methods, which are also helpful for data visualization [Meng, 2016]. Several tools have been implemented as frameworks for the development of bioinformatic pipelines [Leipzig, 2017; Wratten, 2021], in most cases conforming complex workflow managers, such as Galaxy [usegalaxy.org] and NextFlow [www.nextflow.io]. These platforms, however, require a certain degree of technical knowledge in order to be configured, often away from the standard technical level of biomedical researchers and analysts. In the work presented here, we show a pipeline for the integrative analysis of multi-omics data, implemented with the targets package [books.ropensci.org/targets] that, unlike most pipeline toolkits, which are language agnostic or Python-focused, allows data scientists and researchers to work entirely within R. The example presented here performs an integrative multi-omics analysis, combining protein and gene expression data (from public sources such as TCGA) with biological annotations (GO, pathways or custom annotations), and applying distinct dimension reduction techniques (Regularized Canonical Correlations Analysis and Multiple Factor Analysis) implemented in proven reliable packages (mixOmics[mixomics.org/] and FactoMineR[factominer.free.fr/], respectively).
