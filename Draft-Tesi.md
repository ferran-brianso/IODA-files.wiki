Pàgina per anar redactant el draft de la tesi doctoral

**Decideixo posar-me ja amb la versió R Markdown i seguir aquesta plantilla:**
**[https://ulyngs.github.io/oxforddown/index.html](https://ulyngs.github.io/oxforddown/index.html)**

Segons el requeriments de la UB
[http://www.ub.edu/doctorat_biomedicina/docs/Estructura_programa/normativa_tesi_catala.pdf](http://www.ub.edu/doctorat_biomedicina/docs/Estructura_programa/normativa_tesi_catala.pdf)

Pel que fa a la tesi clàssica:

1.1.- Per la redacció de la tesi en aquest format, s’indica a continuació l’estructura que ha de tenir, respectant la normativa general de la Universitat de Barcelona:
- Contingut (índex)
- 1. Introducció
- 2. Objectius
- 3. Metodologia
- 4. Resultats
- 5. Discussió
- 6. Conclusions
- Bibliografia

1.2.- Per altra banda, en la primera pàgina de la tesi s’haurà de fer constar:
- Denominació del Programa de Doctorat (“Programa de Doctorat en Biomedicina”)
- El títol de la tesi
- Nom, cognoms i signatura del doctorand
- Nom, cognoms i signatura del/s director/s de la tesi i del tutor.
- Lloc on s’ha dut a terme la tesi

1.3.- Respecte la llengua de redacció de la tesi:
La redacció de les tesis haurà de ser en una de les dues llengües oficials a la UB (català o castellà) o bé en anglès, entenent aquesta com a llengua del programa i d’ús científic en l’àrea del Programa de Doctorat de Biomedicina. 


# Table of Contents

# Introduction

## Abstract
The general concept of Data Integration can be defined as the combination of data residing in different sources in order to provide the users with a unified view of these data [1]. 
However, the practical meaning of the term Integration may vary from, for instance, the computational combination of data, to the combination of studies performed independently, the simultaneous analysis of multiple variables on multiple datasets, or any possible approach for homogeneously querying heterogeneous data sources. 
Therefore, in many cases, an integrative analysis may be preferable than a simple combination of data from distinct sources. 
Integrative analysis allows not only for the combination of heterogeneous data, but also for the combined use of these data in order to get the most relevant information and, what is better, to be able to extract some information that could not be unveiled by the separated analysis of each of the original data types.

Over the past decade, advancements in omics technologies have facilitated the high-throughput monitoring of molecular and organism processes. 
These techniques have been widely applied to identify biological agents and to characterize biochemical systems, often focusing on the discovery of therapeutic targets and biomarkers related with specific diseases [2,3,4]. 
While many single-omic approaches target comprehensive analysis of genes (genomics), mRNA (transcriptomics), proteins (proteomics), and metabolites (metabolomics) among other, there is still field to improve omics data analyses through integrative methods [5,6]. 
In this sense, the integrative point of view defined in the paragraph above, applied to multi-omics data, is a promising approach to achieve better biomarker development in biomedical research projects, and this is the core idea of this work.

As the field of omics has evolved from analyzing a unique type of data to multiple types, it has been natural to extend the previous use of multivariate techniques to this new situation. 
With this aim classical and new multivariate techniques have been applied to the analysis of multi-omics datasets. 
Many of these techniques are dimension reduction methods that aim at finding main sources of variability in the data while maximizing some information characteristic such as the variance of each dataset, the correlation between groups of variables or other. 
Examples of such techniques are well consolidated methods such as Principal Component Analysis (PCA), Singular Value Decomposition (SVD), Correspondence Analysis (CA), and Partial Least Squares (PLS). Besides these more “novel” approaches have been used such as: Principal Components Regression, Coinertia and Multiple Coinertia Analysis, Generalized SVD, Sparse PLS, Multiple Factor Analysis (MFA), or combined versions of them [7,8,9]. Meng [10], Cavill [11], Wu [12], Subramanian [30], Krassowski [31], and Cantini [32], are good reviews of the state of the art of using multivariate and joint reduction methods for Integrative Multi-Omics Analysis.

Dimension reduction methods, especially those that are able to deal with situations that are typical from the omics context (with many more variables than samples, or possibly sparse matrices with many missing values), have been of great help in visualizing datasets or even for performing variable selection to find biomarkers for a given situation [12]. 
There is however one point where they underperform other approaches, that is, the difficulty in interpreting results from a biological point of view. 
This is relatively reasonable, because the most of these methods work by creating new variables that are some type of linear combination from the original ones. While this is useful, for example, for removing redundancy, this does not provide any clues on what these new dimensions may mean from a biological point of view.

This problem has been known since the beginning of using multivariate methods with omics data, but only a few approaches have been taken to deal with this. 
The first attempts to introduce biological information in the analyses consisted of using the most well-known database of biological functions, the Gene Ontology (GO) [13]. 
Fellenberg [14] introduces a way to integrate Gene Ontology information with Correspondence Analysis to facilitate the interpretation of microarray data. De Tayrac et al. [15] applies multiple factor analysis to the integrative analysis of microarray and DNA copy number data. They apply GO Terms on data visualizations by treating these terms as supplemental information. 
In recent years the representation of biological knowledge has shifted from Gene Ontology to using Gene Sets [16]. Meng and Culhane [10] have introduced the Integrative Clustering with Gene Set Analysis where gene set expression analysis is performed based on multiple omics data; and Tyekucheva et al. [17], go one step further and use the results of Gene Set Expression Analysis (GSEA) to integrate different omics data.

Altogether, the previous approaches show several things: Although the idea that integrating quantitative data with biological knowledge may increase interpretability, the number of successful attempts to do this is still small. 
In this thesis, the use of either classical GO Terms or more flexible annotations (Gene Sets or custom annotations), will be combined with different approaches, and combinations of them if needed, to guide integrative analysis and to improve its biological interpretability from the point of view of the biomedical researchers.

## Background/State of the Art (Faltaria desenvolupar molt més)

### Omics data analyses

3 problemes esencials (veure projecte recerca Alex):

* Omics data may be partly incomplete, especially in multiomics studies, where not all types of data are usually available for all individuals.

* The results of these analyses are difficult to interpret. If we agree that the ultimate goal of many analyzes is a better understanding of the underlying biological processes, for example, in a disease study context, it should be possible to establish a clear relationship between the outcome of an analysis and what this means biologically. And this is not always so.

* These kind of data analytics are difficult to standardize, as it is not easy to make complex pipelines of
multi-omics analyses, which integrate multiple processes with multiple sources, easy to reproduce or
communicate.

Més el problema de la p>>n (Dimensionallity Reduction Techniques; The p>>n situation)

### Integrative analyses

Allows the combination of distinct omics data.

The blind men and the elephant https://en.wikipedia.org/wiki/Blind_men_and_an_elephant

Interpretability is a weak point of most multi omics approaches.

Methods focus much more on feature selection discovery and interaction highlighting measurement than on clinical or biological interpretability.

### Review of existing approaches for multi-omics data integration

MCIA, RGCCA, MFA...
Cavill, 2016; Culhane 2003...

# Objectives

The main objectives of this work are the following: 

1. To make an empirical comparison of some of the currently available dimension reduction techniques applied for the integration of omics data, focused on their ability to include biological annotations, 

2. To develop methods and workflows able to apply these techniques, focusing on the matching of distinct omics datasets relying on biological knowledge, 

3. To apply these methods to specific translational biomedical research cases, such as an integrative analysis of transcriptomics and proteomics data to study ischemic stroke, as well as to public datasets, which can be easily shared and are not as restricted by sample sizes as other projects.

4. To implement the knowledge acquired with this work into the appropriate bioinformatics tools, e.g. R packages or web-based tools, that will be used in future biomedical research projects for providing a better interpretation of this kind of studies.

All these objectives are in agreement with the tasks defined within a project partially supported by Grant MTM2015-64465-C2-1-R (MINECO/FEDER) from the Ministerio de Economía y Competitividad (Spain), to which the PhD Thesis proposed here is related.

# Methodology

## Working phases

Working phases, with the corresponding steps, followed in order to achieve the above objectives:

1. Application of integrative multi-omics methods to (I) the analysis of specific data sets provided by research units from our former affiliation center, VHIR, and other research institutions that we collaborate with [34, 36, 37] and (II) to the integrative analysis of larger data sets from public data bases, such as Breast Cancer samples from the TCGA project [18, 19]. 

2. Development of methods, either in terms of new algorithms or in terms of combinative workflows, which will be able to improve, and facilitate, the analysis and biological interpretation of those data sets to be integrated. 

3. Implementation of the methods developed for this study in the appropriate bioinformatics tools, such as an R package or a web-based application, to facilitate their use in the context of biomedical research projects.

Here follows a brief description of these main five activities, the methods in which they are initially based, the objectives that they are related to, and the corresponding results:

1) Application of some state-of-the-art methods for integrative multi-omics data analysis to the study of human brain tissue samples, collected by the Neurovascular Diseases Laboratory at Vall d’Hebron Research Institute. This part is already finished, and led to publications in 2018 and 2021 [37, 38]. Researchers obtained different omics data from necropsies, which had been processed to obtain mRNA, microRNA and protein expression values. Each dataset had been first analyzed independently using standard bioinformatics protocols [20]. These analyses allowed selecting subsets of relevant features, for each type of data, to be used in the integrative analysis. Among all available options, we decided to use two distinct and complementary approaches: (I) Multiple Co-inertia Analysis implemented in Bioconductor packages made4 [21] and mogsa [22], and (II) Regularized Canonical Correlation Analysis with Sparse Partial Least Squares regression (sPLS), provided by mixomics R package [23]. This work had been presented at some meetings [39, 40, 41, 43] and in an already published extended abstract’s series book [35]. This step had been obviously useful for the achievement of the objective number 3 explained in the previous section, which aims on the study of the regulome’s response to ischemic stroke, but also useful for detecting the advantages and drawbacks of the methods applied, thus setting the basis for the work regarding to objective number 2.

2) Reproduction of the same analyses steps performed in point 1) above with publicly available databases, such as distinct omics data from 150 samples from the TCGA-BRCA collection. This data set contains the expression or abundance of mRNA, miRNA and proteomics for 150 breast cancer samples previously prefiltered, as explained in Rohart et al. [29], and allows identifying a good multi-omics signature to discriminate between Basal, Her2 and Luminal A breast cancer subtypes. This work is already finished, and complies with objectives 3 and 2.

3) Use of all the data sets analyzed up to this point to make a comparison of results between the main implemented methods, and eventually some others, which is the aim of objective 1. This is based on quantitative and qualitative comparison and visualization methods, such as those explained by Thallinger [24] and Martin [25], going from simple Venn diagrams to more complex, network analysis, software such as some specific R packages [20] or Cytoscape [26]. The focus here is to use graphical visualization elements to compare the results of the analyses with and without the addition of biological information.

4) Development of new methods and/or workflows in order to improve and/or combine the benefits from the selected approaches, with focus in those allowing the addition of biological significance to the integration process. Here follows an overview of the methods developed to expand the original datasets (X, Y) with annotations (Ax, Ay) to obtain new blocks of data (Nx, Ny,and Nxy). And the workflow has been implemented adapting the integrative pipelines applied so far to the R targets package [33], a pipeline toolkit that improves reproducibility, skipping unnecessary steps already up to date and showing tangible evidence that the results match the underlying code and data. The development of this targets workflow is intended to comply with the objective number 2 of this working plan. 

5) Implementation of the methods resulting from 4) as a new R package to be submitted to Bioconductor repository [27], and, finally, to complete objective 4 of this thesis plan, as a web application [28] to be used in further steps of the current biomedical research projects in which our collaborators are implied, as well as in future studies.

## Explanation of the methods

**The addition of biological annotations to the data sets being integrated, prior to the integrative analysis itself, can be useful to improve the integration/analysis outcomes as well as their biological interpretability.**

[Passos principals]
A. Pre process omics datasets in order to include biological information before the joint analysis --> Expanded datasets

B. Analysis of the expanded datasets by the use of contrasted joint Dimensionallity Reduction techniques

C. Process semi automation in ease to use tools


0. Start the process already having a couple [punt de millora: admetre 3 o + inputs] of data sets from distinct 'omics sources, mapped to gene ids (if GO annotation has to be performed), containing the results from a selection of differentially expressed genes or most relevant proteins analysis, or similar.
[explicar aquí els requeriments de format dels data sets d'entrada!!]

1. For each input data set, if annotations are not already provided, two distinct basic annotation methods can be performed:

(i) a basic GO mapping, returning annotations to those GO entities for which we find more than a certain number of features (gene ids coming from our data set) annotated to them,
[mostrar formula] [mostrar exemple]

(ii) a Gene Enrichment Analysis (based on Hypergeometric tests against all GO categories, with FDR correction[ref clusterProfiler]) is performed in order to retrieve the most relevant annotations to that set of genes/features. 
[mostrar exemple]

[afegir aquí la opció d'afegir les anotacions com a individus suplementaris enlloc de variables]

![Addition of GO terms overview](https://github.com/ferran-brianso/IODA-files/blob/master/addition_of_GO_terms.png)

Alternatively, manual annotations can be provided (eg. GO terms, canonical pathways, or even annotation to custom entities) as an optional input file. [mostrar el format requerit].

Other annotation methods can be implemented, as functions to be used by the main pipeline, if more complex methods for biological information addition are required.

[Mostrar el format final de les anotacions, com a matrius dels data sets amb anotacions binàries 1/0 com a columnes extra]

Once the annotations are already computed, mapping each feature of the input data set to the corresponding biological entity, they can be used to generate new features (as new rows), computing the average value [punt de millora: ¿funció de ponderació?] of the expression/intensity values from all original features being mapped to the annotated biological entities.

![Expansion by addition of new feats](https://github.com/ferran-brianso/IODA-files/blob/master/addition_of_new_feats.png)

![Snag_216896e](https://user-images.githubusercontent.com/11822013/209190512-09640965-6eed-4068-a90a-9b458ff4616d.png)

![Snag_217d026](https://user-images.githubusercontent.com/11822013/209190728-555bf71e-9572-409d-a62c-2dd3238aff7a.png)

(Traduir) Una vez tenemos las matrices anotadas (parte azul) pasamos a generar las matrices Expandidas (en verde) numerizando estas anotaciones, o sea, calculando la media de las expresiones numéricas de cada individuo para las variables anotadas a cada categoría. Esto se realiza con el producto matricial de los valores numéricos iniciales (expresion, proteinas...) con las matrices traspuestas de sus anotaciones, y luego con la matriz inversa de una matriz diagonal del conteo de cuantas anotaciones ha tenido cada categoría o entidad anotada.

![Snag_2180725](https://user-images.githubusercontent.com/11822013/209190763-b8e7e0ee-9fa4-4191-975b-e40046d42a2b.png)

(Traduir) De esta manera podemos además separar estas matrices expandidas en aquellas que provienen de anotaciones exclusivas de uno u otro data set (Nx, Ny) más la que proviene de las anotaciones compartidas entre ambos (Nxy). En estas matrices, además, podemos incorporar pesos para ponderar la importancia de cada componente (X o Y) si lo vemos oportuno.

![Snag_21bf407](https://user-images.githubusercontent.com/11822013/209191468-3070a406-fcbe-447a-9e71-965fb673b566.png)

### Detail of the integrative data analyses applied...
Mètodes:
 1. Significació biològica, com faig les anotacions
 2. Expansió de les matrius (creació de noves vars a partir de les anotacions)
 3. Anàlisi factorial en detall, + MCIA + RGCCA
 4. TFM sobre workflows i automatització -> Paquet targets en general

Targets PIPELINE concept:

![Snag_2205250](https://user-images.githubusercontent.com/11822013/209192276-3b872b36-5d78-43b8-a782-e8ce4cdf88df.png)

Targets workflow diagram showing the steps corresponding with the complete process: The pipeline starts from (A) a couple of ‘omics-derived input data sets (e.g. pre-processed gene expression and protein abundance matrices). These are converted to R data frames with features in rows and samples in columns. Then, a data frame containing related annotations (B) is created, or loaded, for each given input matrix, and used to expand these original data, in order to end up with a pair of data frames (C) containing the original values plus the average expression/abundance values of the features related to each annotation as new features in additional rows. After that, distinct Dimension Reduction Methods are applied to perform the integrative analysis (D), and finally, an R markdown report (E) is rendered to show steps and main results of the full process. 

## Comparison of ODA results

### Numeric measurement
% variabilitat explicat
segons la estructura de la intersecció de les 2 taules

### Biological interpretation


## R Package Creation


# Results

## Results from the analysis of human brain tissue samples

## Results from the expansion of omics data with biological annotations

Snapshot (F) of one of the heat maps created to show the expanded matrices obtained in (Figura X prèvia, a mètodes, C).
![Snag_2347901](https://user-images.githubusercontent.com/11822013/220705273-8e86776b-69af-45e8-a2e2-d7a360fdf93a.png)


## Results from the analysis of 150 TCGA-BRCA samples

Some of the graphical results of the analysis of the 150 samples from TCGA-BRCA: Heat maps (A, C) and association networks (B, D) resulting from the integration by Regularized Canonical Correlations Analysis with mixomics R package. Performed with the original data sets (A, B) or using data expanded with biological annotations to Gene Ontology (C, D), so adding some GO terms to the features from each source, where the outputs contain higher level of information (higher density in both type of plots). 

![Snag_22dbacf](https://user-images.githubusercontent.com/11822013/220703628-02551970-3b9e-4b0b-aa47-ef2876a29097.png)

## Results from the application of MFA on TCGA-BRCA data with, and without, expanded data

Correlation Circle (left), with most relevant genes, proteins and added GO annotations. Distribution of samples (right) along the first two plotted dimensions. Both results coming from the application of Multiple Factor Analysis (FactoMineR and factoextra R packages) performed on the same 150 samples (Basal, Her2 and LuminalA conditions) from TCGA-BRCA.

![Snag_232c73a](https://user-images.githubusercontent.com/11822013/220704863-af771b1d-0631-4deb-b7f7-911b63eca239.png)

## (Opcional, if possible) Analysis of omics data very similar vs very different in terms of Bio Annotations

# Discussion
Resum de l'article. Apuntant a les conclusions. Comentant problemes i limitacions (emprar combinacions lineals de variables per crear-ne de noves).

Possibles extensions [punts de millora]
- Poder fer servir 3 o més conjunts de dades
- Poder ponderar els pesos de les anotacions, segons tipus, data set d'origen, etc.
- Permetre treballar amb dades faltants o, fins i tot, blocs de dades faltants.
- Millorar les opcions del paquet: mètodes d'anotació bio, mètodes d'integració, tipus de gràfics resultants...

# Conclusions

• The need for a better biological interpretation of multi-omics integrative methods let us to consider the inclusion of biological information during (not after) the analysis process

• We propose a method focused on the expansion of the starting omics datasets, by adding new annotation-derived features to those matrices, before applying the integrative analysis

• This approach allows the inclusion of relevant information from the main biological annotation tools, as well as any custom annotation, combined with the use our preferred Dimension Reduction techniques

• We have implemented a pipeline for reproducible and easy-to-use execution, that facilitates the control of each step, the visualization of results and their reporting to PDF/HTML formats.


# Bibliografy

## References
1) Lenzerini, M. Data integration: A theoretical perspective. PODS, Madison, Wisconsin, USA, 2002. 
2) Cisek, K. Nephrol Dial Transplant. 2015 
3) Wang, K. Expert Rev Proteomics. 2014 
4) Wang, H. Front Med. 2014 
5) Wanichthanarak, K. Biomark Insights. 2015 
6) Gomez-Cabrero, D. BMC Syst Biol. 2014 
7) Wheelock, ÅM. Mol Biosyst. 2013 
8) Lé Cao, K-A. Bioinformatics. 2009 
9) Culhane, AC. BMC Bioinformatics. 2003
10) Meng, C. Brief Bioinformatics. 2016
11) Cavill, R. Brief Bioinformatics. 2016
12) Wu, C. High-Throughput. 2019
13) Ashburner, M. Nature Genetics. 2000
14) Busold, CH. Bioinformatics. 2005
15) de Tayrac, M. BMC Genomics 2009	
16) Huang, DW. Nucl Acids Res. 2009
17) Tyekucheva, S. Genome Biology 2011
18) TCGA Research Network: http://cancergenome.nih.gov/
19) TCGA-BRCA Project: https://portal.gdc.cancer.gov/projects/TCGA-BRCA
20) R Development Core Team. 2008
21) Culhane, AC. Bioinformatics. 2005
22) Meng, C. bioRxiv. 2016
23) Lé Cao, K-A. 2016 https://cran.r-project.org/package=mixOmics
24) Pucher, BM. Brief Bioinform. 2018 
25) Martin, A. BMC Bioinformatics. 2010
26) Cline, MS. Nature Protocols. 2007
27) Huber, W. Nature Methods. 2015
28) Shiny by RStudio: http://shiny.rstudio.com/
29) Rohart, F PLoS Computational Biology 2017
30) Subramanian, I. Bioinformatics and Biology Insights. 2020
31) Krassowski, M. Frontiers in Genetics. 2020
32) Cantini, L.  Nature Communications. 2021
33) Landau, W. M. Journal of Open Source Software. 2021

## Related publications
34) CJ. Rodríguez-Hernández, S. Mateo-Lozano, M. García, C. Casalà, F. Briansó, N. Castrejón, E. Rodríguez, M. Sunol, AM. Carcaboso, C. Lavarino, J. Mora, and C. de Torres. 2016. Cinacalcet inhibits neuroblastoma tumor growth and upregulates cancer-testis antigens. Oncotarget, 7 (13):16112–16129, March 2016. ISSN 1949-2553. [doi: 10.18632/oncotarget.7448](https://doi.org/10.18632/oncotarget.7448).

35) F. Briansó, T. García-Berrocoso, J. Montaner, and A. Sánchez-Pla. 2017. Integrative Analysis of Transcriptomics and Proteomics Data for the Characterization of Brain Tissue after Ischemic Stroke. In: Ainsbury E., Calle M., Cardis E., Einbeck J., Gómez G., Puig P. (eds) Extended Abstracts Fall 2015. Trends in Mathematics, vol 7. Birkhäuser, Cham

36) S. Rodriguez-Fernandez, I. Pujol-Autonell, F. Briansó, D. Perna-Barrull, M. Cano-Sarabia, S. Garcia-Jimeno, A. Villalba, A. Sanchez, E. Aguilera, F. Vázquez, J. Verdaguer, D. Maspoch, and M. Vives-Pi. 2018. Phosphatidylserine-Liposomes Promote Tolerogenic Features on Dendritic Cells in Human Type 1 Diabetes by Apoptotic Mimicry. Front. Immunol, 9:253, February 2018. [doi: 10.3389/fimmu.2018.00253](https://doi.org/10.3389/fimmu.2018.00253)

37) A. Simats, L. Ramiro, T. García-Berrocoso, F. Briansó, R. Gonzalo, L. Martín, A. Sabé, N. Gill, A. Penalba, N. Colomé, A. Sánchez-Pla, F. Canals, A. Bustamante, A. Rosell, J. Montaner. 2020. A mouse brain-based multi-omics integrative approach reveals potential blood biomarkers for ischemic stroke. Molecular & Cellular Proteomics August 31, 2020, mcp.RA120.002283; [doi: 10.1074/mcp.RA120.002283](https://doi.org/10.1074/mcp.RA120.002283)

38) L. Ramiro, T. García-Berrocoso, F. Briansó, L. Goicoechea, A. Simats, V. Llombart, R. Gonzalo, A. Hainard, E. Martínez-Saez, F. Canals, JC. Sanchez, A. Sánchez-Pla, J. Montaner. 2021. Integrative Multi-omics Analysis to Characterize Human Brain Ischemia. Mol Neurobiol 58, 4107–4121 (2021). [doi: 10.1007/s12035-021-02401-1](https://doi.org/10.1007/s12035-021-02401-1)

## Other scientific communications
39) XXVIIIth International Biometric Conference IBC2016 (Jul.2016) Poster presentation.  Integrative Analysis of Transcriptomics and Proteomics Data for the Characterization of Brain Tissue After Ischemic Stroke. F. Briansó, T. García-Berrocoso, J. Montaner, and A. Sánchez.

40) The 15th European Conference on Computational Biology ECCB (Sep.2016) Poster presentation. Multivariate Methods for the Integrative Analysis of Transcriptomics and Proteomic Data in a Study on Ischemic Stroke. F. Briansó, T. García-Berrocoso, J. Montaner, and A. Sánchez-Pla.

41) X Simposi de Neurobiologia de la Societat Catalana de Biologia (Oct.2016) Poster presentation. Exploring brain gene expression changes following ischemic stroke through microarrays. T. García-Berrocoso, L. Goicoechea, A. Simats, F. Briansó, R. Gonzalo, E. Martínez-Saez, T. Moliné, A. Sánchez-Pla, and J. Montaner.

42) 28th Symposium on Cerebral Blood Flow, Metabolism and Function (Apr.2017) Short talk. Perivascular macrophages attract neutrophils to the brain after ischemia. J. Pedragosa, A. Salas-Pérdomo, M. Gallizioli, R. Cugota, F. Briansó, F. Pérez-Asensio, A. Gieryng, B. Kaminska, F. Miró-Mur, and AM. Planas.

43) 28th Symposium on Cerebral Blood Flow, Metabolism and Function (Apr.2017) Poster presentation. Integrative analysis of transcriptomics and proteomics data for the molecular characterization of human brain after ischemic stroke. T. García-Berrocoso, A. Simats, F. Briansó, V. Llombart, A. Hainard, A. Sánchez-Pla, JC. Sanchez, and J. Montaner.

