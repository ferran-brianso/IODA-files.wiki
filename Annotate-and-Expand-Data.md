Detalls dels scripts creats per a la preparació de les dades òmiques, en termes d'afegir anotacions biològiques i expandir les seves "matrius d'expressió" afegint categories biològiques...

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
