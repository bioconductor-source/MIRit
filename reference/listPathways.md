# List all the available biological pathways in KEGG, Reactome and WikiPathways

This function can be used to retrieve a list of valid biological
pathways present in KEGG, Reactome and WikiPathways.

## Usage

``` r
listPathways(organism, database)
```

## Arguments

- organism:

  The name of the organism under consideration. The different databases
  have different supported organisms. To see the list of supported
  organisms for a given database, use the
  [`supportedOrganisms()`](https://jacopo-ronchi.github.io/MIRit/reference/supportedOrganisms.md)
  function

- database:

  The name of the database to use. It must be one of: `KEGG`,
  `Reactome`, and `WikiPathways`

## Value

A `character` vector containing the pathway names present in the
specified database.

## Note

This function uses the `graphite` package to retrieve biological
pathways from KEGG, Reactome and WikiPathways.

## References

Sales, G., Calura, E., Cavalieri, D. et al. graphite - a Bioconductor
package to convert pathway topology to gene network. BMC Bioinformatics
13, 20 (2012), <https://doi.org/10.1186/1471-2105-13-20>.

## Author

Jacopo Ronchi, <jacopo.ronchi@unimib.it>

## Examples

``` r
# list the mouse pathways present in WikiPathways
listPathways("Mus musculus", "WikiPathways")
#>   [1] "Statin pathway"                                                                  
#>   [2] "Cholesterol biosynthesis"                                                        
#>   [3] "Selenium metabolism / selenoproteins"                                            
#>   [4] "TGF-beta signaling pathway"                                                      
#>   [5] "Hedgehog signaling pathway"                                                      
#>   [6] "Glucuronidation"                                                                 
#>   [7] "EBV LMP1 signaling"                                                              
#>   [8] "Estrogen signaling"                                                              
#>   [9] "Transcriptional activation by Nfe2l2 in response to phytochemicals"              
#>  [10] "Methylation"                                                                     
#>  [11] "EPO receptor signaling"                                                          
#>  [12] "Amino acid conjugation of benzoic acid"                                          
#>  [13] "Type II interferon signaling (IFNG)"                                             
#>  [14] "Apoptosis"                                                                       
#>  [15] "Nod-like receptor (NLR) signaling pathway"                                       
#>  [16] "Retinol metabolism"                                                              
#>  [17] "ErbB signaling pathway"                                                          
#>  [18] "Aflatoxin B1 metabolism"                                                         
#>  [19] "Mitochondrial gene expression"                                                   
#>  [20] "Estrogen metabolism"                                                             
#>  [21] "Polyol pathway"                                                                  
#>  [22] "SIDS susceptibility pathways"                                                    
#>  [23] "Endochondral ossification"                                                       
#>  [24] "Selenium micronutrient network"                                                  
#>  [25] "Folic acid network"                                                              
#>  [26] "Oxidation by cytochrome P450"                                                    
#>  [27] "Oxidative damage response"                                                       
#>  [28] "Dopaminergic neurogenesis"                                                       
#>  [29] "Regulation of cardiac hypertrophy by miR-208"                                    
#>  [30] "MicroRNAs in cardiomyocyte hypertrophy"                                          
#>  [31] "Glycolysis and gluconeogenesis"                                                  
#>  [32] "Iron homeostasis"                                                                
#>  [33] "Cytoplasmic ribosomal proteins"                                                  
#>  [34] "Glutathione metabolism"                                                          
#>  [35] "Apoptosis modulation by HSP70"                                                   
#>  [36] "Acetylcholine synthesis"                                                         
#>  [37] "Mechanisms associated with pluripotency"                                         
#>  [38] "One-carbon metabolism and related pathways"                                      
#>  [39] "Kennedy pathway"                                                                 
#>  [40] "Heme biosynthesis"                                                               
#>  [41] "GPCRs, class A rhodopsin-like"                                                   
#>  [42] "Hepatocyte growth factor receptor signaling"                                     
#>  [43] "Splicing factor NOVA regulated synaptic proteins"                                
#>  [44] "Complement activation, classical pathway"                                        
#>  [45] "Ptf1a related regulatory pathway"                                                
#>  [46] "Hypertrophy model"                                                               
#>  [47] "Heart development"                                                               
#>  [48] "Neural crest differentiation"                                                    
#>  [49] "Alzheimer's disease"                                                             
#>  [50] "Serotonin receptor 2 and STAT3 signaling"                                        
#>  [51] "SREBF and miR33 in cholesterol and lipid homeostasis"                            
#>  [52] "Serotonin and anxiety-related events"                                            
#>  [53] "Serotonin and anxiety"                                                           
#>  [54] "BDNF pathway"                                                                    
#>  [55] "Striated muscle contraction"                                                     
#>  [56] "Purine metabolism"                                                               
#>  [57] "Chemokine signaling pathway"                                                     
#>  [58] "PPAR signaling pathway"                                                          
#>  [59] "Fatty acid oxidation"                                                            
#>  [60] "G protein signaling pathways"                                                    
#>  [61] "miRNAs and TFs in iPS Cell Generation"                                           
#>  [62] "Osteoblast signaling"                                                            
#>  [63] "Spinal cord injury"                                                              
#>  [64] "TNF-alpha NF-kB signaling pathway"                                               
#>  [65] "Mapk cascade"                                                                    
#>  [66] "Primary focal segmental glomerulosclerosis (FSGS)"                               
#>  [67] "Focal adhesion: PI3K-Akt-mTOR signaling pathway"                                 
#>  [68] "Gene regulatory network modelling somitogenesis"                                 
#>  [69] "White fat cell differentiation"                                                  
#>  [70] "Notch signaling pathway"                                                         
#>  [71] "p53 signaling"                                                                   
#>  [72] "miR302-367 promoting cardiomyocyte proliferation"                                
#>  [73] "Mecp2 and associated Rett syndrome"                                              
#>  [74] "Electron transport chain"                                                        
#>  [75] "G13 signaling pathway"                                                           
#>  [76] "Translation factors"                                                             
#>  [77] "Glycogen metabolism"                                                             
#>  [78] "Eicosanoid synthesis"                                                            
#>  [79] "Fatty acid omega-oxidation"                                                      
#>  [80] "ESC pluripotency pathways"                                                       
#>  [81] "p38 Mapk signaling pathway"                                                      
#>  [82] "ApoE and miR-146 in inflammation and atherosclerosis"                            
#>  [83] "Tyrobp causal network in microglia"                                              
#>  [84] "Microglia pathogen phagocytosis pathway"                                         
#>  [85] "Lung fibrosis"                                                                   
#>  [86] "Parkinson's disease"                                                             
#>  [87] "Ectodysplasin A signaling in hair follicle development"                          
#>  [88] "Novel Jun-Dmp1 pathway"                                                          
#>  [89] "BMP signaling pathway in eyelid development"                                     
#>  [90] "Hfe effect on hepcidin production"                                               
#>  [91] "Factors and pathways affecting insulin-like growth factor (IGF1)-Akt signaling"  
#>  [92] "IL-1 signaling pathway"                                                          
#>  [93] "Prostaglandin synthesis and regulation"                                          
#>  [94] "Myometrial relaxation and contraction pathways"                                  
#>  [95] "Wnt signaling in kidney disease"                                                 
#>  [96] "Robo4 and VEGF signaling pathways crosstalk"                                     
#>  [97] "ACE inhibitor pathway"                                                           
#>  [98] "mir-193a and MVP in colon cancer metastasis"                                     
#>  [99] "miR-127 in mesendoderm differentiation"                                          
#> [100] "Wnt signaling"                                                                   
#> [101] "Oxidative stress response"                                                       
#> [102] "G1 to S cell cycle control"                                                      
#> [103] "Distal convoluted tubule 1 (DCT1) cell"                                          
#> [104] "Ethanol metabolism resulting in production of ROS by CYP2E1"                     
#> [105] "Nuclear receptors in lipid metabolism and toxicity"                              
#> [106] "Eicosanoid lipid synthesis map"                                                  
#> [107] "TCA cycle"                                                                       
#> [108] "Sphingolipid metabolism overview"                                                
#> [109] "Glycerolipids and glycerophospholipids"                                          
#> [110] "Cholesterol metabolism with Bloch and Kandutsch-Russell pathways"                
#> [111] "Eicosanoid metabolism via cyclooxygenases (COX)"                                 
#> [112] "Eicosanoid metabolism via lipoxygenases (LOX)"                                   
#> [113] "Eicosanoid metabolism via cytochrome P450 monooxygenases"                        
#> [114] "One-carbon metabolism"                                                           
#> [115] "Omega-3 / omega-6 fatty acid synthesis"                                          
#> [116] "Omega-9 fatty acid synthesis"                                                    
#> [117] "PDGFR-alpha and STMN1 cooperate to exacerbate cytotoxic effects of vinblastine"  
#> [118] "Oxidative stress and redox pathway"                                              
#> [119] "Circulating monocytes and cardiac macrophages in diastolic dysfunction"          
#> [120] "Complement and coagulation cascades"                                             
#> [121] "Elongation of (very) long chain fatty acids"                                     
#> [122] "Osteoclast signaling"                                                            
#> [123] "Inflammatory response pathway"                                                   
#> [124] "Blood clotting cascade"                                                          
#> [125] "Lipids measured in liver metastasis from breast cancer"                          
#> [126] "Sphingolipid metabolism (integrated pathway)"                                    
#> [127] "Regulation of Pgc1a expression by a Gsk3b-Tfeb signaling axis in skeletal muscle"
#> [128] "GDNF/RET signaling axis"                                                         
#> [129] "Peroxiredoxin 2 induced ovarian failure"                                         
#> [130] "Mapk signaling pathway"                                                          
#> [131] "Deregulation of renin-angiotensin system by SARS-CoV infection"                  
#> [132] "Hypoxia-dependent self-renewal of myoblasts"                                     
#> [133] "Hypoxia-dependent proliferation of myoblasts"                                    
#> [134] "Hypoxia-dependent differentiation of myoblasts"                                  
#> [135] "Na/K-ATPase/Src signaling"                                                       
#> [136] "Burn wound healing"                                                              
#> [137] "Fibrin complement receptor 3 signaling pathway"                                  
#> [138] "Oxylipins pathways"                                                              
#> [139] "Proteasome degradation"                                                          
#> [140] "Biogenic amine synthesis"                                                        
#> [141] "Regulation of actin cytoskeleton"                                                
#> [142] "Lac-Phe pathway"                                                                 
#> [143] "Comprehensive IL-17A signaling"                                                  
#> [144] "Dravet syndrome: Scn1a-A1783V point mutation model"                              
#> [145] "Globo series sphingolipid metabolism"                                            
#> [146] "Synthesis and degradation of ketone bodies"                                      
#> [147] "Exercise-induced circadian regulation"                                           
#> [148] "Steroid biosynthesis"                                                            
#> [149] "Calcium regulation in cardiac cells"                                             
#> [150] "Signal transduction of S1P receptor"                                             
#> [151] "FAS pathway and stress induction of HSP regulation"                              
#> [152] "Leptin-insulin signaling overlap"                                                
#> [153] "Integrin-mediated cell adhesion"                                                 
#> [154] "miR-1 in cardiac development"                                                    
#> [155] "Pentose phosphate pathway"                                                       
#> [156] "Insulin signaling"                                                               
#> [157] "Amino acid metabolism"                                                           
#> [158] "Leptin and adiponectin"                                                          
#> [159] "Wnt signaling pathway and pluripotency"                                          
#> [160] "Glutathione and one-carbon metabolism"                                           
#> [161] "Focal adhesion"                                                                  
#> [162] "Toll-like receptor signaling"                                                    
#> [163] "Oxidative phosphorylation"                                                       
#> [164] "Arachidonate epoxygenase / epoxide hydrolase"                                    
#> [165] "Metapathway biotransformation"                                                   
#> [166] "Fatty acid beta-oxidation"                                                       
#> [167] "Fatty acid biosynthesis"                                                         
#> [168] "Tryptophan metabolism"                                                           
#> [169] "Nucleotide GPCRs"                                                                
#> [170] "GPCRs, small ligand"                                                             
#> [171] "Monoamine GPCRs"                                                                 
```
