Welcome to the IODA wiki!

# IODA
Personal repository of my PhD Thesis project about Integrative Omics Data Analysis

## Propòsit del present repositori
Repositori creat per reunir/controlar/resumir la informació relativa al meu projecte de tesi doctoral sobre la _incorporació d'informació biològica per l'anàlisi integratiu de dades òmiques_. Aquesta tesi s'està duent a terme, des de finals de 2016, dins del **Programa de Doctorat en Biomedicina de la Universitat de Barcelona**, sota la direcció del Dr. Alex Sánchez Pla, del **Departament de Genètica, Microbiologia i Estadística**, concretament a l'**àrea de Bioinformàtica (línia de recerca en Estadística en Bioinformàtica)**.

### Propòsit i indicacions sobre aquesta pàgina
La idea és anar penjant aquí les explicacions principals del que s'ha fet, el que es planifica per fer i el que es vagi fent, amb enllaços als scripts i informes concrets (estiguin dins d'aquest mateix repositori o a fora), amb referències clares, i també qualsevol detall que pugui ser d'utilitat guardar, mantenint-ho tot de forma centralitzada i amb control de canvis.
En principi, redactarem en anglès tot allò que formi part dels detalls de la metodologia de les eines aplicades o pugui servir per a la producció de comunicacions científiques, i deixarem en català els comentaris d'organització relatius a la feina, detalls acadèmics...
Prioritzarem posar la informació en apartats i subapartats ben definits, tipus wiki, per tal de poder-hi accedir i fer-los servir després
de forma modular i pràctica.

# Thesis objectives
1. To make an empirical comparison of some of the currently available dimension reduction techniques applied for the integration of omics data, focused on their ability to include biological annotations,
2. To develop methods and workflows able to apply these techniques, focusing on the matching of distinct omics datasets relying on biological knowledge,
3. To apply these methods to specific translational biomedical research cases, such as an integrative analysis of transcriptomics and proteomics data to study ischemic stroke, as well as to public datasets, which can be easily shared and are not as restricted by sample sizes as other projects.
4. To implement the knowledge acquired with this work into the appropriate bioinformatics tools, e.g. R packages and web-based tools, that will be used in future biomedical research projects for providing a better interpretation of this kind of studies.

_All these objectives are in agreement with the tasks defined within a project partially supported by Grant MTM2015-64465-C2-1-R (MINECO/FEDER) from the Ministerio de Economía y Competitividad (Spain), to which the PhD Thesis proposed here is related._

# Working plan
Al document de Pla de Recerca de Maig de 2017, s'especifiquen les següents tasques principals:

## Main tasks/milestones
* 2016-2017: Application of integrative multi-omics methods to the study of human brain samples within the VHIR's Ischemic Stroke project
* 2017.Q2-2018.Q1: Reproduction of the analysis with data from the TCGA-LUAD project
* 2017.Q4-2018.Q4: Quantitative and qualitative comparison of results
* 2018.Q3-2019-Q2: Development of new methods and/or workflows to improve the integration process
* 2019.Q1-2019.Q4: Implementation of R packages and a web-based application

A data d'avui (finals Desembre 2018) tenim:
* 2016-2017: Application of integrative multi-omics methods to... Ischemic Stroke project. **FET (falta repetir anàlisi amb darrers criteris i llistes que la Tere em passarà. Previst per 2019.Q1). Donarà lloc a un article (el de tipus biomèdic)**
* 2017.Q2-2018.Q1: Reproduction of the analysis with data from the TCGA-LUAD project **ONGOING. S'ha fet amb mostres d'OV (falta generar els PDFs d'informe amb el Sweave)**
* 2017.Q4-2018.Q4: Quantitative and qualitative comparison of results **PENDENT (falta trobar mètoide de comparació). Anem tard però no afecta massa la resta**
* 2018.Q3-2019-Q3: Development of new methods and/or workflows to improve the integration process **ONGOING (incorporar coneix bio via expanded matrix...). Aquest punt i l'anterior donaran lloc a un article (el principal, de tipus bioinfo)**
* 2019.Q1-2019.Q4: Implementation of R packages and a web-based application **PENDENT. Serà l'article de tipus tècnic.**

## Terminis inmediats
El calendari actual (a finals de desembre de 2018) passa per:
* Repetir anàlisi de mostres humanes d'ictus. Per principis 2019.
* Acabar anàlisi bàsic de 16, 30 i 100 mostres de TCGA.OV. Per 2019.Q1.
* Incorporar coneix. biològic a l'anàlisi de TCGA.OV. Per 2019.Q2.
* Concretar mètode/s de comparació de resultats.
* ...

# Conceptes basics:
- En quins punts utilitzem la info bio? early or late integration?
- Com mesurem l'aportació d'aquesta info integrada?
- Quins criteris apliquem per afegir info biològica a les llistes de gens?
- Amb quins criteris mapegem elements que no són pròpiament gens _sensu stricto_ (prots, miRNAs, metabolits...) a gens?
- Com representem gràficament els resultats de la integració, de forma que ens permeti visualitzar-ne els efectes?

# Main bibliographic references (i d'on prové la cita)
* [Gomez-Cabrero, D. BMC Syst Biol. 2014](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4101704/) (PlaRec2017: need to improve IODA)
* [Lé Cao, K-A. Bioinformatics. 2009](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2781751/) (PlaRec2017: "novel" IODA approaches, integrOmics = mixOmics)
* [Culhane, AC. BMC Bioinformatics. 2003](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-4-59) (PlaRec2017: "novel" IODA approaches, CIA)
* [Meng, C. Briefings in Bioinformatics. 2016](https://academic.oup.com/bib/article/17/4/628/2240645) (PlaRec2017: review of IODA approaches)
* [Busold, CH. Bioinformatics. 2005](https://academic.oup.com/bioinformatics/article/21/10/2424/208235) (PlaRec2017: Integrating GO)
* Culhane, AC. Bioinformatics. 2005
* Meng, C. bioRxiv. 2016
* Lé Cao, K-A. 2016 https://CRAN.R-project.org/package=mixOmics
* 

# Secondary references (i d'on prové la cita)
* Lenzerini, M. Data integration: A theoretical perspective. PODS, Madison, Wisconsin, USA, 2002 (PlaRec2017)
* Cisek, K. Nephrol Dial Transplant. 2015 (PlaRec2017: discovery biomarkers on diseases)
* Wang, K. Expert Rev Proteomics. 2014 (PlaRec2017: discovery biomarkers on diseases)
* Wang, H. Front Med. 2014 (PlaRec2017: discovery biomarkers on diseases)
* Wanichthanarak, K. Biomark Insights. 2015 (PlaRec2017: need to improve IODA)
* Wheelock, ÅM. Mol Biosyst. 2013 (PlaRec2017: "novel" IODA approaches)
* Ashburner, M. Nature Genetics. 2000 (PlaRec2017: GO)
* [de Tayrac, M. BMC Genomics 2009](https://bmcgenomics.biomedcentral.com/articles/10.1186/1471-2164-10-32) (PlaRec2017: MFA)
* [Huang, DW. Nucl Acids Res. 2009](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2615629/) (PlaRec2017: Gene Sets)
* [Tyekucheva, S. Genome Biology 2011](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2011-12-10-r105) (PlaRec2017: GSEA)
* Cline, MS. Nature Protocols. 2007
* Huber, W. Nature Methods. 2015
* 

# Related publications
## see [Publications](https://github.com/ferran-brianso/IODA/wiki/Publications)

# Scientific communications
## see [Communications](https://github.com/ferran-brianso/IODA/wiki/Communications)


# Altres enllaços d'interès

Aquest curs veig q al capítol 5 apareix l’AFM i parla de la idea de ponderar grups. Típicament es fa amb els valors propis però podríem veure si es fàcil fer-ho amb la informació biològica
[http://factominer.free.fr/course/MOOC.html](http://factominer.free.fr/course/MOOC.html)


# ...