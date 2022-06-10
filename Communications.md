
# Poster presentation at XXVIII International Biometrics Conference. Victoria, Canada. Jul 2016
## _Multivariate Methods for the Integrative Analysis of Transcriptomics and Proteomic Data in a Study on Ischemic Stroke._

***

# Poster presentation at the 15th European Conference on Computational Biology ECCB. The Hague, Netherlands. Sep 2016
## _Integrative Analysis of Transcriptomics and Proteomics Data for the Characterization of Brain Tissue After Ischemic Stroke._
Briansó F, García-Berrocoso T, Simats A, Montaner J, Sánchez-Pla A.
### ABSTRACT:
In this project, protein and gene expression values obtained from human brain tissue samples –collected by the Neurovascular Diseases Laboratory at Vall d’Hebron Research Institute– have been analysed independently, using standard bioinformatics protocols, to select features separating areas affected and non-affected by ischemic stroke. From the resulting lists of selected features, two distinct approaches for projectionbased multivariate analysis have been applied to characterize the groups. The first approach used Regularized Canonical Correlation Analysis (RCCA), with the R miXomics package, to provide a visualization of individual relationships between features. The second approach used Multiple Coinertia Analysis (MCIA) and Gene Set Analysis, with the made4 and mogsa R packages, for presenting samples, features
and its associated biological information –annotations to the Gene Ontology database– in a common projection space. Both approaches could be combined to show distinct but complementary aspects of relations between genes and proteins, with the aim to improve the knowledge extracted from the multi-omics analysis, in order to finally obtain a better understanding of the biological processes related with ischemic stroke.

***

# Poster presentation at X Simposi de Neurobiologia de la Societat Catalana de Biologia. Oct 2016
## _Exploring brain gene expression changes following ischemic stroke through microarrays._
García-Berrocoso T, Goicoechea L, Simats A, Briansó F, Gonzalo R, Martínez-Saez E, Moliné T, Sánchez-Pla A, Montaner J.

***

# Short talk at 28th Symposium on Cerebral Blood Flow, Metabolism and Function. Apr 2017
## _Perivascular macrophages attract neutrophils to the brain after ischemia._
Pedragosa J, Salas-Pérdomo A, Gallizioli M, Cugota R, Briansó F, Pérez-Asensio F, Gieryng A, Kaminska B, Miró-Mur F, Planas AM.
***

# Poster presentation at 28th Symposium on Cerebral Blood Flow, Metabolism and Function. Apr 2017
## _Integrative analysis of transcriptomics and proteomics data for the molecular characterization of human brain after ischemic stroke._
García-Berrocoso T, Briansó F, Simats A, Llombart V, Hainard A, Sanchez JC, Sánchez-Pla A, Montaner J.
### ABSTRACT:
Ischemic stroke is a complex neurovascular disease that ranks as a leading cause of death and disability worldwide. While at vascular level the treatment of stroke is rapidly progressing to benefit more patients, the use of neuroprotectant drugs to avoid infarct growth has not succeeded yet. To understand better the pathophysiology of stroke and how to fight to reduce those dramatic outcomes by new therapeutic strategies, many molecular and signaling pathways have been studied in ischemic brains. Even some first massive approaches, at least in brain proteomics, have been already conducted to find these molecular changes. However a broad analysis of gene expression changes in human brain after stroke has not been conducted so far. Our aim was to identify and to verify molecular changes at brain level, to combine multiple omics analyses and to interpret the results in a biological context to give a deep understanding of this pathology.

***

# Poster presentation at 4th European Stroke Organisation Conference. Gothenburg, Sweden. May 2018
## _Multi-omics analysis to characterize human brain ischemia: An integromic approach to discover new biomarkers and potential neuroprotectant targets._
García-Berrocoso T, Simats A, Briansó F, Ramiro L, Goicoechea L, Hainard A, Gonzalo R, Sanchez JC, Sánchez-Pla A, Montaner J.
### ABSTRACT:
_Background and Aims_: Neuroprotective drugs have not succeeded in their translation to stroke treatment and new biomarkers are sought to help in stroke management. The use of proteomics and transcriptomics to characterize the human brain after stroke and to understand stroke pathophysiology might help develop new therapeutic strategies, including biomarkers’ monitoring. _Method_: Flash-frozen post-mortem brain samples from infarct core (IC) and healthy contralateral (CL) areas of 6 stroke patients were analyzed through quantitative label-free mass-spectrometry proteomics and gene expression microarrays. Selected candidates were replicated in 5 new brain samples by Western Blot or RT-qPCR. Verified candidates were qualified by ELISA in blood temporal profiles of 11 ischemic strokes (<4.5h, 24h, 7d). Integrative analysis of both omics was performed by regularized canonical correlations and was combined with biological annotations (miXomics & mogsa R packages). _Results_: From the 90 proteins and 192 genes altered in IC areas (FDR<0.1, fold-change>|3|), 14 candidates were replicated in brain and 8 were detected in blood with different temporal profiles, mostly showing higher levels in the hyperacute phase. When both omics datasets were merged, a network of the best correlations highlighted new gene-protein connections and underlined sets of molecules involved in immune system and inflammation, cell metabolism and synaptic transmission, with different contribution of genes and proteins in those pathways. _Conclusion_: We have integrated and validated changes due to ischemia at protein and transcript levels in human brain samples. Some of the discovered candidates showed potential as stroke biomarkers and some flagship molecules might be interesting therapeutic candidates.

***

# Poster presentation at XXIX International Biometrics Conference. Jul 2018
## _Addition of biological knowledge to the integrative analysis of multi-omics data in the characterization of brain tissue after ischemic stroke._
Briansó F, García-Berrocoso T, Simats A, Montaner J, Sánchez-Pla A.
### ABSTRACT: 
Research in biomedicine has the main goal to identify the components that characterize the functioning, or the miss-functioning, of living organisms. Understanding the relationship between these components (genes, proteins and other features), is a key step in order to gain a deeper knowledge on how they work in the biological systems. The integrative analysis of data coming from the distinct currently available omics technologies is nowadays a commonly used approach to achieve that goal. However, despite some recent efforts, there is not yet a unified definition of the omics data integration concept, nor any complete taxonomy of related methodologies (Gomez-Cabrero 2014). Several tools (Berger 2014), mainly based on dimension reduction techniques (Culhane 2016) and/or network analyses (Mitra 2013), but also machine learning (Zhou 2011) and literature mining methods (Tsoi 2017), have been adapted to the omics challenge. Some recent approaches, such as the ones published in Guthke 2015 or derived from Horvath 2005, for gene regulatory networks, and Gholami 2016 for gene set integrative analysis, have focused on the addition of biological knowledge, but there is still a lack of methods able to properly integrate the massive multi-omics data with the knowledge gathered in biological annotation data bases, in such a way that the representation of results could be easy to understand from the point of view of clinical and biomedical researchers. To address this demand, in the work presented here, the base
idea proposed by Busold et al. in 2005, of expanding the omics data matrices with the annotations from biological data bases, such as Gene Ontology (GO Consortium 2017) or KEGG pathways (Kanehisha 2000), have been extended and combined with some other integrative analysis and visualization tools, most of them available as R and Bioconductor packages (R Core Team 2017 and Huber 2015). More concretely, we extended and weighted protein and gene expression data matrices, coming from samples of patients who suffered ischemic stroke, collected by the Neurovascular Diseases Lab at Vall d’Hebron Research Institute, with the aim to integrate expression data and annotated knowledge from both sources, and obtain a better understanding of the biological differences between infarcted and healthy contra-lateral brain areas.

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
### ABSTRACT: 
Integrative analysis of multiple omics data allows, not only for the combination of heterogeneous data, but also for the combined use of biological data to extract information that could not be unveiled by the separated analysis of each of the original data types [Gomez-Cabrero, 2014]. One common approach to omics integration is using dimension reduction methods, which are also helpful for data visualization [Meng, 2016]. Several tools have been implemented as frameworks for the development of bioinformatic pipelines [Leipzig, 2017; Wratten, 2021], in most cases conforming complex workflow managers, such as Galaxy [usegalaxy.org] and NextFlow [www.nextflow.io]. These platforms, however, require a certain degree of technical knowledge in order to be configured, often away from the standard technical level of biomedical researchers and analysts. In the work presented here, we show a pipeline for the integrative analysis of multi-omics data, implemented with the targets package [books.ropensci.org/targets] that, unlike most pipeline toolkits, which are language agnostic or Python-focused, allows data scientists and researchers to work entirely within R. The example presented here performs an integrative multi-omics analysis, combining protein and gene expression data (from public sources such as TCGA) with biological annotations (GO, pathways or custom annotations), and applying distinct dimension reduction techniques (Regularized Canonical Correlations Analysis and Multiple Factor Analysis) implemented in proven reliable packages (mixOmics[mixomics.org/] and FactoMineR[factominer.free.fr/], respectively).
