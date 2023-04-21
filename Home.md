Welcome to the IODA wiki!

# IODA
Personal repository of my PhD Thesis project about **Integrative Omics Data Analysis**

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

# Current Tasks
Tasques actuals en marxa a mitjans de 2021. **Primer llista d'idees pendents, seguida de la relació de dies en que ens hem reunit i el detall de la feina que s'ha anat fent**.

* Mesurar la similaritat semàntica de la info de les anotacions
https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4256219/
* ¿Factoritzar les matrius un cop hi hem integrat les anotacions?
* ¿Fer-ho un cop tinguem la integració de les òmiques més anotacions?
* Preparar data sets on la info biològica sigui molt semblant

### 2023-04-21:
Ja tinc Rmd pel draft de la tesi funcional. Vaig afegint continguts i regenerant el PDF a cada pas. He creat repo a github https://github.com/ferran-brianso/draftPhDRmd

### Alguns meets de 2023 no reportats

### 2022-12-22:
* https://www.sfbi.fr/emplois/offre/202211220635-stage-integration-of-a-priori-biological-knowledge-in-multi-omics-analysis-methods
This has been the focus of the last decade, where an astonishing number of multi-omics methods have been flourishing in the literature (Hesami et al., 2022). Very recently, in order to understand the capabilities of all these tools, benchmarks have been published (Cantini et al., 2021; Meng et al., 2016; Pierre-Jean et al., 2020; Rappoport and Shamir, 2018).
* https://www.frontiersin.org/articles/10.3389/fgene.2021.783713/full

### 2022-10-07:
* Comentem estat de les tasques
* Quedem en fer la presentació @UB el dia 20
* Possible font de dades COVID (multi-omics) https://www.pnas.org/doi/full/10.1073/pnas.2018030117
* Possible font de dades COVID (multi-tissue) https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE183071
* Next meet: dia 13 PASSAR-LI ABANS CODI TARGETS AMB MFA COMPLET!!


### 2022-09-28:
* Comentem sobre la petició d'ajuda econòmica
* Preparo doc i el passo a Alex i a la UB

### 2022-09-15:
* Taula feta. Anotem terminis aprox i detall d'algunes de les activitats
* Preparar presentació a UB (a partir de la del CEB)

### 2022-09-07:
* Reprenem activitat després de vacances
* Feina pel dia 14: Preparar taula de WP amb les seves tasques concretes (per fer seguiment tipus Gantt)

### 2022-05-11: 
* PREPARAR ELS MATERIALS DE LA XERRADA DEL CEB (que assajarem dimarts 17 o dijous 19)
* Acabar run del MFA.v2 a partir del codi de l'Alex, indicant condicions experimentals
* Executar codi MFA.v2 amb les dades de ictus del VHIR
* Mirar de fer l'anotació amb goProfiler (per a GO, GeneSets i/o Pathways)
* Llegir paper Benchmark "2021_BenchmarkingMultiOmics.pdf"
* Donar cop d'ull al llibre [https://compgenomr.github.io/book/]

### 2022-05-02: 
* Córrer MFA amb les dades de 2 datasets, i de 5 datasets
* Revisar el centrat a 0!!
* I revisar com entrem els pesos

### 2022-04-25: Ja tenim la nova versió de annotate_and_expand per al MFA
* Actualitzo scripts a github
* Veure com ho combinem per al MFA (3 datasets ppals + 2 complem)
* Preparar un altre dataset d'exemple
* Passar a l'Alex les matrius a punt (amb dades centrades a 0)
<img width="489" alt="Snag_26bd212" src="https://user-images.githubusercontent.com/11822013/165145306-64383b1f-0239-45f1-a3e4-492d3c6ec1a4.png">

### 2022-03-24: Comentem detall de com afegim les anotacions
* MFA opció 1: Xt Yp A (activa, A igual que Xt i Yp)
* MFA opció 2: Xt Yp A (suplementaria, A secundaria, per il·lustrar)
* Afegir matriu d'anotacions conjuntes At intersecció Ap
* Ponderar aquesta matriu conjunta per pes dels VEPs de les matrius del MFA de X i de Y

### 2022-01-19: Revisem draft abtract CEB
* Editem nova versió de l'abstract per la [CEB Madrid 2022](http://halweb.uc3m.es/cebmadrid/index.html).
* Alex em passa dades exposoma per veure exemples d'objectes multiassay/experiment.

### 2022-01-13:
* Reprenem reunions amb Alex. 
* No he pogut configurar el tema del [SummarizedExperiment](https://www.bioconductor.org/help/course-materials/2019/BSS2019/04_Practical_CoreApproachesInBioconductor.html) (¿insistim o ho deixem? --> mirem si amb el link anterior ho aclaro)
* Estic preparant anotació biològica via [ClusterProfiler](https://yulab-smu.top/biomedical-knowledge-mining-book/index.html). El mateix equip proposa [GOSemSim](https://yulab-smu.top/biomedical-knowledge-mining-book/) com a paquet d'anàlisi de similaritat semàntica.

### 2021-10-06:
* Quasi a punt resum anual. Falten afegir refes actuals, que revisem amb Alex: Subramanian 2020, Krassowski 2020 i Cantini 2021
* Alex ja té exemple MFA. Quan pugui, executar amb indicació dels cancer subtypes de les mostres del TCGA.

### 2021-09-29:
* Haig de presentar resum anual de tesi a secretaria de doctorat!
* Comentem amb l'Alex quins canvis hem de fer a la versió de 2020 i m'hi poso.

### 2021-09-16:
* Ja hem adaptat l'script d'anotar i expandir per a dos data inputs
* Afegirem sistema estandard per afegir anotacions via Enrichment Analysis clàssic amb **Cluster Profiler** (que permet comparativa de resultats d'anotació). Veure si després es pot fer amb altres DB (pathways..?)

### 2021-09-10:
* Veure com crear SummarizedExperiment --> MultiAssayExperiment... per treballar amb diversos experiments (derivats de l'ExpressionSet)
* Si podem fer això, preparar scripts per treballar amb N data sets.

### 2021-08-28 i 2021-09-02:
* **Decidim muntar tot el sistema de scripts de les diferents parts de l'anàlisi com un projecte RStudio amb CVS de Github. Passo tots els scripts actuals a (https://github.com/ferran-brianso/IODA-scripts) i deixem aquest Repo (IODA-files) com a allotjament per a wiki i la resta de continguts, però ja no els scripts del futur paquet...**

### 2021-08-21: 
* Ja he habilitat, a la versió 2 de [AnnotateAndExpandData_targets](https://github.com/ferran-brianso/IODA/blob/master/AnnotateAndExpandData_targets_v2.zip), un sistema per llegir les anotacions d'un fitxer de text enlloc de fer-les a partir de la GO.

### 2021-08-17: 
* Revisem versió Targets del Annotate_and_expand... i mirem resultats previs del pipeline de Mixomics
* Cal poder fer un sistema d'anotacions més complex, amb més criteri, però per ara farem la funció per llegir anotacions predefinides en un fitxer de text.
* Alex mira com es feia per poder acotar que les categories GO recuperades no siguin redundants (evitar que s'anotin les categories superiors si ja en tenim una de filla ben anotada).

### 2021-08-12: 
* Hem adaptat les funcions d'anotar i expandir una taula de dades òmiques al format Targets: [AnnotateAndExpandData_targets.zip](https://github.com/ferran-brianso/IODA/blob/master/AnnotateAndExpandData_targets.zip)
![](https://github.com/ferran-brianso/IODA/blob/master/AnnotateAndExpandData_targets.png)
* Ara procedirem a adaptar també els scripts de integració del pipeline previ.

### 2021-06-02: 
* Hem mirat el paquet Targets, i adaptarem el/s pipeline/s del projecte de tesi al format que ells proposen. Un script base de crida als objectes i a les funcions, que genera un report html fet amb Rmd de forma molt directa.
* Proves fetes amb l'exemple del propi paquet, que farem servir, ampliat, per a un taller al Retrat del GRBIO2021 de juliol.

### 2021-05-12: 
* Passo a l'Alex la versió més recent de l'script d'expansió de les matrius d'expressió amb dades d'anotacions de GO: [20210512_expand.breast.TCGA.data.R](https://github.com/ferran-brianso/IODA/blob/master/20210512_expand.breast.TCGA.data.R)

Script que expandeix les matrius d'expressió afegint:
1. en columnes, les anotacions binàries a categories GO
2. en files, la mitjana (o la suma) de les expressions d'aquells valors de gens anotats a les GO

En aquest cas, agafo un dataset de TCGA inclòs a mixomics (150 mostres x 200 gens) i anoto a GO de manera molt simple (escollint les GO categs amb >10 gens de la meva llista inclosos en elles), per acabar donant una matriu amb les expressions dels gens (en 200 files) + 6 files extra amb les mitjanes calculades a partir de les 6 GO anotades.

Detall de nomenclatura i estructura de les matrius que vaig obtenint: 
* 'genes': Matriu d'exprs inicial, amb 150 mostres x 200 gens
* 'categ.matrix': Matriu d'anotacions binàries, 200 gens x 6 GO
* 'anot.matrix': Matriu amb les expressions dels 200 gens x les 150 mostres + 6 anotacions binàries a categs concatenades en columna, 200 x 156
* 'expand.matrix': Matriu expandida amb tot, 206 (gens + mitjanes de GO) x 156 (mostres + GO binàries)
* 'ann.expr.matrix': Matriu final amb les exprs dels gens + les mitjanes de les 6 categs concatenades en files x cada una de les mostres (ja sense categs binàries), 206 x 150

### 2021-04-14: 
* Proves per intentar trobar dades a [https://www.omicsdi.org/](https://www.omicsdi.org/). 
* De moment, la cerca per browser no funciona bé, ja que no ostra cap resultat si es filtra per 'omics type'. A més, quan finalment s'accedeix a un dels experiments, el problema és que es poden descarregar els fitxers crus originals, però no les taules de features (i menys encara les toptables ranquejades) processades.
* Revisats també els continguts del capítol 11 de [Computational Genomics with R](https://compgenomr.github.io/book/biological-interpretation-of-latent-factors.html), que parla de l'anàlisi multi-òmica i la interpretació biològica dels factors latents generats en aquest procés. 

### 2021-04-07: Principals entrebancs en les feines en marxa fins ara:
* ¿Com trobo datasets semblants en anotacions? Els construeixo jo mateix a partir de dades prèvies...
* ¿Com implemento les diferents opcions de reducció de dimensions (p.ex. les opcions del Mixomics/Diablo més les del RGCCA... en una mateix script/paquet? Potser m'hauria de quedar sols un paquet de R que faci la feina dura i preparar el meu com a wrapper per a aquest? Quin agafo doncs?

### 2021-02-10: Reunió feta (però sense apunts registrats aquí). 
Terminis de Nadal no assolits, però tot en marxa. (Espero tenir-ho per Q2)

### 2020-12-18: Reunió prèvia a Vacances Nadal.
* Proposem terminis per a les següents tasques pendents:
* **23-Des:** Preparar un altre data set per incorporar al paquet que crearem (potser amb exemple de info biològica diferent i info bio. molt semblant?)
* **30-Des:** Presentar alternatives al RCCA del mixomics per a la part d'integració
* **7-Gen:** Revisar estructura del pipeline d'anàlisis

### 2020-12-09: Poques novetats. Revisem estat dels temes pendents.

### 2020-11-18: Poques novetats. Vaig presentar informe anual a la UB
* Presentat informe anual a la UB https://github.com/ferran-brianso/IODA/blob/master/AnnualReport%20FerranBrianso%20November2020.pdf amb resposta satisfactòria de la comisió de seguiment.

### 2020-11-03: Hem revisat els resultats un cop hem integrat info d'anotacions com a files annexes als data sets
* Preparar sistema per escollir categories d'anotació a afegir a cada data set (que siguin diferents i específiques, segons enriquiment...)
* Començar a donar estructura de paquet als scripts
* Buscar alternativa al RCCA de mixomics pq sigui més àgil i flexible
* Alex em passarà referència del shiny que ha fet en Pol per a antologia de nutrició

### 2020-10-28: Ja tenim resultats un cop hem integrat info d'anotacions com a files annexes als data sets
* Podem comparar outputs del mixomics amb i sense categories GO com a features afegides a les files de les dades (g: i p:)
* Les categories afegides a gens i prots eren les mateixes (derivades d'anotar per topGO a BP sense mirar enriquiment, i considerants sols aquelles GO amb un nombre d'elements, siguin gens o prots, >= a 10), però NO caldria -> ¿Potser tocaria anotar sols aquelles GO i/o Pathways que surtin enriquits per gens i prots, respectivament?
* veure scripts https://github.com/ferran-brianso/IODA/blob/master/IntegrativeAnalysis_part2_miXomics.R i https://github.com/ferran-brianso/IODA/blob/master/IntegrativeAnalysis_part2_miXomics_AnnMatr.R pels detalls del codi

### 2020-10-21: Esperant resultats un cop hem integrat info d'anotacions com a files annexes als data sets
* (Parlem amb Ricardo també sobre un estudi que fa ell a la UEB)
* Hem de poder veure les categories GO com si fossin nous 'feats' (associats a gens o a prots) en els resultats
* No cal que les categories afegides a gens i prots siguin les mateixes (sí calia quan les afegíem com a columnes, com si fossin mostres extra).

### 2020-10-07: Pendent comparació numèrica de resultats expandits amb anotacions i sense
* Info de Fisher: Loadings dels valors propis, Inercia, % Variabilitat explicada
* Superposició de les xares resultants?
* Donar pes als valors de les anotacions a les GO, perque no quedin apartades com a un altre grup a les gràfiques tipus PCA... Mirem abans com queda si afegim la info d'anotacions com a files extra (a la dimensió dels feats, gens o prots, com a suma de les expressions).

### 2020-09-16: Completat anàlisi mixomics amb dades de 150 pacients TCGA.breast
* No fem reunió, però vaig preparant resultats per a comparar-los dps amb els data sets anotats.

### 2020-09-10: En marxa pipeline (mixomics+mogsa) amb les dades de breast.TCGA. 
* Donem cop d'ull als resultats del GoProfiles: Revisar opció que fa test comparatiu per categoria.
* Farem l'anàlisi integratiu primer tal qual i després afegint les anotacions com a columnes annexes (expandides) a les mostres.

### 2020-09-02: Completada la part de mirar les anotacions des del punt de vista de goProfiles
* https://github.com/ferran-brianso/IODA/wiki/breast.TCGA-data-set
* veure script https://github.com/ferran-brianso/IODA/blob/master/20200825_breast.TCGA_topGO_goProfiles.R

### 2020-08-26: Continuar amb l'expansió de les dades del TCGA. Ens plantegem de mirar similaritat semàntica i factoritzar

### 2020-07-15: Expansió de dades de breast.TCGA 
Preparació i expansió de les dades de breast cancer de TCGA amb info d'anotacions biològiques.
* https://github.com/ferran-brianso/IODA/wiki/breast.TCGA-data-set
* veure script https://github.com/ferran-brianso/IODA/blob/master/20200825_breast.TCGA_topGO_goProfiles.R

### 2020-07-07: Reproducció pipeline mixomics amb dades de LUSC TCGA
FET. Veure scripts 
* https://github.com/ferran-brianso/IODA/blob/master/20200707_getDataWithTCGA2STAT_getLUSCdata.R
* https://github.com/ferran-brianso/IODA/blob/master/20200707_IODA_part2_miXomics_withLUSCdata.R


# Conceptes basics:
- En quins punts utilitzem la info bio? early or late integration?
- Quins criteris apliquem per afegir info biològica a les llistes de gens?
-  " Expandir amb totes les GO anotades a la llista de gens de cada mostra 
-  " Expandir amb les categories GO enriquides per malaltia/pathway
-  " Valor (w i 1-w) de ponderació per a cada matriu d'anotacions, a partir de similaritat semàntica. Sobre K GO categories enriquides respecte a la malaltia/pathway d'interès.
- Val la pena comparar les matrius d'anotacions corresponents (GOProfiles, Similaritat semàntica)
- Amb quins criteris mapegem elements que no són pròpiament gens _sensu stricto_ (prots, miRNAs, metabolits...) a gens?
- Com mesurem l'aportació d'aquesta info integrada?
-  " Tenim grups més clars (sample-focused)? Tenim millors biomarcadors (feature-focused)? 
- Com representem gràficament els resultats de la integració, de forma que ens permeti visualitzar-ne els efectes?
- 

# Bibliographic references
see [[References]]

# Related publications
see [[Publications]]

# Scientific communications
see [[Communications]]

# Altres enllaços d'interès


Dades de càncer (TCGA...) preparades ja en format matriu... [http://linkedomics.org/login.php](http://linkedomics.org/login.php)
En concret, podem fer servir dades de [http://linkedomics.org/data_download/TCGA-OV/](http://linkedomics.org/data_download/TCGA-OV/)

Aquest curs veig q al capítol 5 apareix l’AFM i parla de la idea de ponderar grups. Típicament es fa amb els valors propis però podríem veure si es fàcil fer-ho amb la informació biològica
[http://factominer.free.fr/course/MOOC.html](http://factominer.free.fr/course/MOOC.html)

Enllaç a la vignette de mixomics que explica Multi-block Discriminant Analysis
[https://mixomicsteam.github.io/Bookdown/diablo.html](https://mixomicsteam.github.io/Bookdown/diablo.html)

# Old Working plan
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
* 2017.Q4-2018.Q4: Quantitative and qualitative comparison of results **PENDENT (falta trobar mètode de comparació). Anem tard però no afecta massa la resta**
* 2018.Q3-2019-Q3: Development of new methods and/or workflows to improve the integration process **ONGOING (incorporar coneix bio via expanded matrix...). Aquest punt i l'anterior donaran lloc a un article (el principal, de tipus bioinfo)**
* 2019.Q1-2019.Q4: Implementation of R packages and a web-based application **PENDENT. Serà l'article de tipus tècnic.**

## Terminis inmediats
El calendari actual (a finals d'Abril de 2019) passa per:
* PREPARAR INFORME DE SEGUIMENT ANUAL --> FET (presentat el dia 1 d'Abril)
* Repetir anàlisi de mostres humanes d'ictus. (ACABO AQUESTA SETMANA)
* Acabar anàlisi bàsic de 16, 30 i 100 mostres de TCGA.OV. Per 2019.Q1. Fet, però sense dades GO. (PREPARAR RESULTATS)
* Incorporar coneix. biològic a l'anàlisi de TCGA.OV. Per 2019.Q2. (EN MARXA)
* Concretar mètode/s de comparació de resultats.
* ...
