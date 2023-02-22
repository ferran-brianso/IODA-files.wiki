Pàgina per anar redactant el draft de la tesi doctoral

Segons el requeriments de la UB
[http://www.ub.edu/doctorat_biomedicina/docs/Estructura_programa/normativa_tesi_catala.pdf](http://www.ub.edu/doctorat_biomedicina/docs/Estructura_programa/normativa_tesi_catala.pdf)

Pel que fa a la tesi clàssica:

1.1.- Per la redacció de la tesi en aquest format, s’indica a continuació l’estructura que ha de tenir, respectant la normativa general de la Universitat de Barcelona:
- Contingut (índex)
- Introducció
- Objectius
- Metodologia
- Resultats
- Discussió
- Conclusions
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

## State of the Art...

## Omics data analyses

3 problemes esencials (veure projecte recerca Alex):

* Omics data may be partly incomplete, especially in multiomics studies, where not all types of data are usually available for all individuals.

* The results of these analyses are difficult to interpret. If we agree that the ultimate goal of many analyzes is a better understanding of the underlying biological processes, for example, in a disease study context, it should be possible to establish a clear relationship between the outcome of an analysis and what this means biologically. And this is not always so.

* These kind of data analytics are difficult to standardize, as it is not easy to make complex pipelines of
multi-omics analyses, which integrate multiple processes with multiple sources, easy to reproduce or
communicate.

Més el problema de la p>>n (Dimensionallity Reduction Techniques; The p>>n situation)

## Integrative analyses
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

Pipeline de R basado en el paquete targets, que permite controlar pasos, visualizar el flujo de trabajo, generar informes rmd --> HTML



# Results

# Discussion

[punts de millora]
- Poder fer servir 3 o més conjunts de dades
- Poder ponderar els pesos de les anotacions, segons tipus, data set d'origen, etc.


# Conclusions

# Bibliografy