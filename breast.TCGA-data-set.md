# Aplicació al data set de breast.TCGA (del paquet mixomics) del concepte d'expansió amb info biològica

veure link [https://mixomicsteam.github.io/Bookdown/diablo.html](https://mixomicsteam.github.io/Bookdown/diablo.html) a mixomics on explica el data set.

"This data set is a small subset of the full data set from The Cancer Genome Atlas that can be analysed with the DIABLO framework. It contains the expression or abundance of three matching omics data sets: mRNA, miRNA and proteomics for 150 breast cancer samples (Basal, Her2, Luminal A) in the training set, and 70 samples in the test set. The test set is missing the proteomics data set."

Simplement carreguem el paquet miXomics i el data set:
`library(mixOmics)`
`data("breast.TCGA")`

Un cop carregades i revisades les dades, tenim 200 gens i 142 prots per a les mateixes 150 mostres.
Per afegir info biològica als gens no hi ha problema, ja que podem utilitzar la funció `annFUN.org` del paquet `topGO` per mapejar a GO terms a partir dels gene symbols. Veure el següent script:

* https://github.com/ferran-brianso/IODA/wiki/breast.TCGA-data-set

El problema però és amb les proteïnes, que hem de linkar primer a gens (o buscar anotació directa d'aquestes a GO a les BBDD).
**Problema: No identifico quins IDs són els de les prots del data set.**

[1] "14-3-3_epsilon"          "4E-BP1"                  "4E-BP1_pS65"            
  [4] "4E-BP1_pT37"             "4E-BP1_pT70"             "53BP1"                  
  [7] "A-Raf_pS299"             "ACC1"                    "ACC_pS79"               
 [10] "AMPK_alpha"              "AMPK_pT172"              "ANLN"                   
 [13] "AR"                      "ARID1A"                  "ASNS"                   
 [16] "ATM"                     "Akt"                     "Akt_pS473"              
 [19] "Akt_pT308"               "Annexin_I"               "B-Raf"                  
 [22] "Bak"                     "Bax"                     "Bcl-2"                  
 [25] "Bcl-xL"                  "Beclin"                  "Bid"                    
 [28] "Bim"                     "C-Raf"                   "C-Raf_pS338"            
 [31] "CD31"                    "CD49b"                   "CDK1"                   
 [34] "Caspase-7_cleavedD198"   "Caveolin-1"              "Chk1"                   
 [37] "Chk1_pS345"              "Chk2"                    "Chk2_pT68"              
 [40] "Claudin-7"               "Collagen_VI"             "Cyclin_B1"              
 [43] "Cyclin_D1"               "Cyclin_E1"               "DJ-1"                   
 [46] "Dvl3"                    "E-Cadherin"              "EGFR"                   
 [49] "EGFR_pY1068"             "EGFR_pY1173"             "ER-alpha"               
 [52] "ER-alpha_pS118"          "ERK2"                    "FOXO3a"                 
 [55] "Fibronectin"             "GAB2"                    "GATA3"                  
 [58] "GSK3-alpha-beta"         "GSK3-alpha-beta_pS21_S9" "HER2"                   
 [61] "HER2_pY1248"             "HER3"                    "HER3_pY1289"            
 [64] "HSP70"                   "IGFBP2"                  "INPP4B"                 
 [67] "IRS1"                    "JNK2"                    "JNK_pT183_pT185"        
 [70] "K-Ras"                   "Ku80"                    "LBK1"                   
 [73] "Lck"                     "MAPK_pT202_Y204"         "MEK1"                   
 [76] "MEK1_pS217_S221"         "MIG-6"                   "Mre11"                  
 [79] "N-Cadherin"              "NF-kB-p65_pS536"         "NF2"                    
 [82] "Notch1"                  "P-Cadherin"              "PAI-1"                  
 [85] "PCNA"                    "PDCD4"                   "PDK1_pS241"             
 [88] "PI3K-p110-alpha"         "PKC-alpha"               "PKC-alpha_pS657"        
 [91] "PKC-delta_pS664"         "PR"                      "PRAS40_pT246"           
 [94] "PRDX1"                   "PTEN"                    "Paxillin"               
 [97] "Pea-15"                  "RBM3"                    "Rad50"                  
[100] "Rb_pS807_S811"           "S6"                      "S6_pS235_S236"          
[103] "S6_pS240_S244"           "SCD1"                    "STAT3_pY705"            
[106] "STAT5-alpha"             "Shc_pY317"               "Smad1"                  
[109] "Smad3"                   "Smad4"                   "Src"                    
[112] "Src_pY416"               "Src_pY527"               "Stathmin"               
[115] "Syk"                     "Transglutaminase"        "Tuberin"                
[118] "VEGFR2"                  "XBP1"                    "XRCC1"                  
[121] "YAP_pS127"               "YB-1"                    "YB-1_pS102"             
[124] "alpha-Catenin"           "beta-Catenin"            "c-Kit"                  
[127] "c-Met_pY1235"            "c-Myc"                   "eEF2"                   
[130] "eEF2K"                   "eIF4E"                   "mTOR"                   
[133] "mTOR_pS2448"             "p27"                     "p27_pT157"              
[136] "p27_pT198"               "p38_MAPK"                "p38_pT180_Y182"         
[139] "p53"                     "p70S6K"                  "p70S6K_pT389"           
[142] "p90RSK_pT359_S363"      