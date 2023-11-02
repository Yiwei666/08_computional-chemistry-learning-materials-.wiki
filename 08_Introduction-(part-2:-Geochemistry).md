### 1. Trace element partitioning between silicate melts – A molecular dynamics approach

- https://doi.org/10.1016/j.gca.2017.02.017

**1. Introduction**

The use of trace elements as tracers of magmatic processes in the Earth’s interior is a standard tool on the geochemist’s workbench and as such, these elements have received much attention throughout the last decades ([Goldschmidt, 1937](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0095), [Ringwood, 1966](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0200), [Blundy and Wood, 2003](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0040), [Shaw, 2006](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0215)). The distribution of an element between phases involved in a geochemical reaction is conventionally quantified with the [partition coefficient](https://www.sciencedirect.com/topics/earth-and-planetary-sciences/partition-coefficient) D. D is defined as the concentration ratio of element X between two phases 
 and 
 (e.g. a mineral and a melt) ([Beattie et al., 1993](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0025)):
(1)

Knowledge of these partition coefficients is essential for quantitative modelling of mineral-melt reactions and the corresponding experimental studies are numerous (e.g. [Green, 1994](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0100), [Stalder et al., 1998](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0230), [Klein et al., 2000](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0130), [Corgne and Wood, 2002](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0050), [Pertermann et al., 2004](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0180), [Sun and Liang, 2011](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0235), [Beyer et al., 2013](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0030)). D values are not constants but may strongly depend on pressure, temperature and compositions of both mineral and melt. The most widely used model to predict mineral-melt partition coefficients is based on the lattice strain theory ([Blundy and Wood, 1994](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0035)). The model predicts partition coefficients by evaluating the mismatch in atomic radius and charge when a trace element is substituted for a major element in a regular [crystal lattice](https://www.sciencedirect.com/topics/earth-and-planetary-sciences/crystal-lattice). It has been applied and adjusted successfully in many studies ([Wood and Blundy, 1997](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0275), [van Westrenen et al., 2001](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0250), [van Westrenen and Draper, 2007](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0255), [Sun and Liang, 2011](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0235), [Corgne et al., 2012](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0055), [Davis et al., 2013](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0060), [Sun and Liang, 2013](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0240)).

By definition, the lattice strain model is focused on crystal structure and treats a potential influence of the corresponding melt indirectly. There is some debate about what control melt structure exerts on partitioning. Many recent studies address this issue with conclusions varying from insignificant influence to severe influence resulting in several orders of magnitude difference in D values ([Kohn and Schofield, 1994](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0135), [O’Neill and Eggins, 2002](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0170), [Mysen, 2004](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0165), [Prowatke and Klemme, 2005](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0185), [Huang et al., 2006](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0115), [Schmidt et al., 2006](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0205), [Evans et al., 2008](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0070), [Girnis et al., 2013](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0085)). Results of such studies are even harder to interpret as, in contrast to crystals, the structure of most melts and the local environment of trace elements therein is usually not well constrained. Recently, [Simon et al. (2013)](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0220) addressed this issue and performed extended X-ray absorption fine structure (EXAFS) measurements of yttrium in silicate and [aluminosilicate](https://www.sciencedirect.com/topics/earth-and-planetary-sciences/aluminosilicate) glasses with compositions taken from previous partitioning experiments ([Prowatke and Klemme, 2005](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0185)). They found a correlation between the preferential partitioning of Y into depolymerized melts and changes in Y coordination as well as Y–O distances in the glass. Molecular simulations provide another potentially powerful approach to investigate trace element partitioning. In particular, they offer a unique insight into structural properties of melts and crystals alike, while simultaneously providing access to many of their physicochemical and thermodynamic properties. Up till now most simulation studies have investigated element partitioning by statically calculating defect and solution energies in crystals and relating these properties to lattice strain theory ([Purton et al., 1997](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0190), [Purton et al., 2000](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0195), [van Westrenen et al., 2000](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0245), [Allan et al., 2003](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0020)). On the other hand, studies explicitly focusing on melt properties are rare. [Zhang and Yin (2012)](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0280) performed two-phase coexistence first principles molecular dynamics (MD) simulations to study the partitioning of carbon and other light elements between metal and [silicate melts](https://www.sciencedirect.com/topics/earth-and-planetary-sciences/silicate-melt). In an exploratory study, our research group used an approach based on classical MD to directly calculate trace element partitioning between a melt pair in the CaO-Al2O3-SiO2 system ([Haigis et al., 2013](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0105)). The MD simulations were combined with a thermodynamic integration scheme ([Frenkel and Smit, 2002](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0080)) to obtain the free energy difference of an element exchange reaction between the two melts, which directly relates to partitioning. Most recently, we applied a first principles MD approach combined with thermodynamic integration to explore the underlying mechanisms of Ni partitioning between metal and silicate melts ([Künzel et al., 2017](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0145)).

In this contribution we aim to further investigate the potential of this method by calculating trace element partition coefficients for several experimentally well known systems. The goals of this study are (a) to predict partition coefficients from first-principles and classical model systems where experimental data are available and (b) to elucidate the effect of melt structure on the predicted partitioning behavior. The first goal also serves as a benchmark for the capability of this method to make reliable predictions for systems where experimental data are lacking. We use molecular dynamics simulations in conjunction with thermodynamic integration ([Marx and Hutter, 2012](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0155)) to simulate partitioning of minor elements between several silicate melts. We explicitly focus on the effect of melt composition because the element exchange with a crystal usually involves coupled substitutions. Taking these into account would further complicate the thermodynamic integration approach we aim to test and needs to be discussed in future simulations involving this method. Therefore, our model systems are a gabbroic and granitic melt, similar in composition to coexisting melts investigated by [Schmidt et al. (2006)](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0205), as well as a Ti bearing silicate melt pair, resembling melts studied by [Prowatke and Klemme (2005)](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0185). Note that we by no means suggest that the two Ti-bearing melts are coexisting in nature. We rather evaluate the effect of melt composition on mineral-melt partitioning by assuming a virtually unchanged crystal as opposed to a changing corresponding melt (see original experimental study, [Prowatke and Klemme, 2005](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0185), for details). We chose to investigate the trace elements Y, La and As for two reasons. Firstly, experimental data for these elements are readily available for the investigate melt systems and secondly, all three elements have the same formal charge (3+) but varying ionic radii (Y 1.04 Å, La 1.17 Å, As 0.58 Å, [Shannon, 1976](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0210)), making it possible to use the same substitution for Al3+ during thermodynamic integration (see below). The [atomic interactions](https://www.sciencedirect.com/topics/earth-and-planetary-sciences/atomic-interaction) are either described by first-principles methods or classical force fields to compare their suitability for the thermodynamic integration approach. Also, the first-principles simulations may be used as reference points for end members of classical integrations (see Section [2.2](https://www.sciencedirect.com/science/article/pii/S0016703717301072#s0020)).

First-principles MD is based on quantum mechanics, usually in the form of [density functional theory](https://www.sciencedirect.com/topics/earth-and-planetary-sciences/density-functional-theory) (DFT, [Hohenberg and Kohn, 1964](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0110), [Kohn and Sham, 1965](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0140)) and provides an essentially parameter-free description of the total energy of any given set of atoms. In many cases it has been shown to be highly accurate and predictive, also in investigating the structure and properties of melts over a range of pressures and temperatures ([Alfè et al., 2002](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0015), [de Koker et al., 2013](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0065), [Muñoz Ramo and Stixrude, 2014](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0160)). However, first-principles methods are limited by their comparatively high computational cost, allowing simulations of typically up to about a hundred atoms for MD simulations of complex silicate melts. Classical simulations, on the other hand, rely on force fields to describe atomic interactions. This makes the simulation of significantly larger systems and longer simulation times computationally affordable and thus enables the study of processes such as diffusion or the structure of melts and fluids beyond nearest neighbor distances. However, classical force fields can only be as accurate as the training set used for its parametrization. Here, we use an advanced [ionic interaction](https://www.sciencedirect.com/topics/earth-and-planetary-sciences/ionic-interaction) potential that has been successfully applied to simulate oxides and silicate crystals, melts and glasses (e.g. [Jahn and Madden, 2007](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0125), [Adjaoud et al., 2011](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0010), [Finkelstein et al., 2014](https://www.sciencedirect.com/science/article/pii/S0016703717301072#b0075)).




### 2. 

- 






### 3. 

- 






### 4. 

- 







### 5. 

- 








### 6. 

- 







### 7. 

- 






### 8. 

- 






