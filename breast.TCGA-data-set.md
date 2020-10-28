# Aplicació al data set de breast.TCGA (del paquet mixomics) del concepte d'expansió amb info biològica

veure link [https://mixomicsteam.github.io/Bookdown/diablo.html](https://mixomicsteam.github.io/Bookdown/diablo.html) a mixomics on explica el data set.

"This data set is a small subset of the full data set from The Cancer Genome Atlas that can be analysed with the DIABLO framework. It contains the expression or abundance of three matching omics data sets: mRNA, miRNA and proteomics for 150 breast cancer samples (Basal, Her2, Luminal A) in the training set, and 70 samples in the test set. The test set is missing the proteomics data set."

Simplement carreguem el paquet miXomics i el data set:
`library(mixOmics)`
`data("breast.TCGA")`

Un cop carregades i revisades les dades, tenim 200 gens i 142 prots per a les mateixes 150 mostres.
Per afegir info biològica als gens no hi ha problema, ja que podem utilitzar la funció `annFUN.org` del paquet `topGO` per mapejar a GO terms a partir dels gene symbols.


El problema però és amb les proteïnes, que hem de linkar primer a gens (o buscar anotació directa d'aquestes a GO a les BBDD).
**Problema: No identifico quins IDs són els de les prots del data set.**

[1] "14-3-3_epsilon"          "4E-BP1"                  "4E-BP1_pS65"            
  [4] "4E-BP1_pT37"             "4E-BP1_pT70"             "53BP1"                  
  [7] "A-Raf_pS299"             "ACC1"                    "ACC_pS79"               
 [10] "AMPK_alpha"              "AMPK_pT172"              "ANLN"                   
... ... ...
[136] "p27_pT198"               "p38_MAPK"                "p38_pT180_Y182"         
[139] "p53"                     "p70S6K"                  "p70S6K_pT389"           
[142] "p90RSK_pT359_S363"      

El que he fet és buscar, a mà, les correspondències entre aquests noms de prots i els seus gens, visitant [www.uniprot.org](https://www.uniprot.org/) i fent les cerques per humà allà.

El resultat té aquesta pinta (veure fitxer [prots_mapped.txt](https://github.com/ferran-brianso/IODA/blob/master/prots_mapped.txt)):

"14-3-3_epsilon"	YWHAE

"4E-BP1"	EIF4EBP1

"53BP1"	TP53BP1

... ...

"p53"	TP53

"p70S6K"	RPS6KB1

"p90RSK_pT359_S363"	RPS6KA1

Però sols hem pogut identificar amb certes garanties 111 de les 142 entrades (la majoria perquè eren repetides, i la resta per a no obtenir un resultat prou clar a UniProt.

A partir d'aquí, veure com fem el procés amb l'script https://github.com/ferran-brianso/IODA/blob/master/20200825_breast.TCGA_topGO_goProfiles.R

Obtenim una primera comparativa de les anotacions obtingudes a partir de les dades de cada data set amb el goProfiles:

![](https://github.com/ferran-brianso/IODA/blob/master/goProfiles.png)

Les dades d'anotació generades per l'script mencionat just abans, serveixen per alimentar la part d'anàlisi integrativa emprant mixomics, on podem fer el procés amb i sense anotacions afegides com a files extra a les features (siguin gens o prots, de fet a totes dues matrius).

Els scripts per a aquesta funció són https://github.com/ferran-brianso/IODA/blob/master/IntegrativeAnalysis_part2_miXomics.R i https://github.com/ferran-brianso/IODA/blob/master/IntegrativeAnalysis_part2_miXomics_AnnMatr.R

I alguns dels resultats a revisar són els cercles de correlació i les xarxes de relació (sense anotacions a dalt, amb anotacions a sota):

![](https://github.com/ferran-brianso/IODA/blob/master/corrCircle.06.png)
![](https://github.com/ferran-brianso/IODA/blob/master/corrCircle.06.Ann.png)
![](https://github.com/ferran-brianso/IODA/blob/master/relNetwork0.6.png)
![](https://github.com/ferran-brianso/IODA/blob/master/relNetwork0.6.Ann.png)

així com també les taules amb els valors dels elements de les xarxes, que estan en els següents fitxers:

https://github.com/ferran-brianso/IODA/blob/master/relNetworkValues0.5.csv

https://github.com/ferran-brianso/IODA/blob/master/relNetworkValues0.5.Ann.csv

Pels que d'entrada cal destacar que passem de tenir 139 relacions > |0.5| sense anotacions o tenir-ne 612 amb les GO afegides.