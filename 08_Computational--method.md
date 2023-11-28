### 1. The mobility and solvation structure of a hydroxyl radical in a water nanodroplet: a Born–Oppenheimer molecular dynamics study

- https://pubs.rsc.org/en/content/articlehtml/2021/cp/d1cp01830b

Computational methods

DFT-based Born–Oppenheimer molecular dynamics (BOMD) simulations were carried out using the Quickstep module of the CP2K package[28](https://pubs.rsc.org/en/content/articlehtml/2021/cp/d1cp01830b#cit28) in which a Gaussian-typed basis is used to describe the wave functions while an auxiliary plane-wave basis is used to describe the electron density.[29](https://pubs.rsc.org/en/content/articlehtml/2021/cp/d1cp01830b#cit29) To account for the unpaired electron of OH*, spin-polarized DFT calculations were performed using the BLYP exchange–correlation functional.[30,31](https://pubs.rsc.org/en/content/articlehtml/2021/cp/d1cp01830b#cit30) Short MD simulations with the B3LYP hybrid functional were performed to check the effect of self-interaction error in the BLYP functional. Grimme's dispersion correction DFT-D3 with a zero damping function[32](https://pubs.rsc.org/en/content/articlehtml/2021/cp/d1cp01830b#cit32) was applied to account for weak dispersion interactions. A double zeta valence polarized (DZVP) Gaussian basis set[33](https://pubs.rsc.org/en/content/articlehtml/2021/cp/d1cp01830b#cit33) was chosen with the Goedecker–Teter–Hutter (GTH) norm conserving pseudopotentials[34,35](https://pubs.rsc.org/en/content/articlehtml/2021/cp/d1cp01830b#cit34) for core electrons. BOMD simulations were performed under the canonical (NVT) ensemble with a 1 fs time step. The temperature was set at 300 K via coupling to a Nose–Hoover[36](https://pubs.rsc.org/en/content/articlehtml/2021/cp/d1cp01830b#cit36) thermostat chain, with a time constant of 0.1 ps.

The simulation system consists of one OH* radical and 191 water molecules, forming a nearly spherical shape with a ∼10 Å radius. This water droplet was placed in the center of a 40 × 40 × 40 Å3 cubic box, which allows the formation of an air–water interface and prevents it from interacting with its adjacent periodic images. Two different initial positions for OH* were adopted, where the distances between OH* and the center of mass of the water droplet (RCOM-OH*) are 10.3 Å (at the surface) and 1.5 Å (in the interior region), respectively ([Fig. 1](https://pubs.rsc.org/en/content/articlehtml/2021/cp/d1cp01830b#imgfig1)). Henceforth, the two resulting trajectories are labelled as Sint and Ssur, respectively. The total simulation time was 150 ps for both trajectories.

To identify the relative position where the radical was located with respect to the air–water interface, Voronoi analyses were performed using “Voro++” software.[37](https://pubs.rsc.org/en/content/articlehtml/2021/cp/d1cp01830b#cit37) For a specific configuration, the coordinates of all the oxygen atoms (including the radical oxygen) were used to form a three-dimensional point set. After performing Voronoi tessellation in the 40 × 40 × 40 Å3 cubic box, positions of each oxygen atom are classified into three categories. Oxygen atoms whose Voronoi cell shares a boundary with the cubic box (with its Voronoi cell volume larger than 30 Å3) are assigned to the surface layer. Oxygen atoms with at least one surface-layer neighbour are assigned to the subsurface layer. The remaining oxygen atoms are assigned in the inner (interior) region of the water droplet.

To quantify the free energy barrier of transferring a hydrogen atom from a neighbouring water molecule to the hydroxyl radical, slow-growth free energy calculations[38](https://pubs.rsc.org/en/content/articlehtml/2021/cp/d1cp01830b#cit38) were performed using the difference between the O–H and O*–H distances as the constraint variable R. Hereafter, O and H are used to denote the oxygen and hydrogen atoms from water molecules, while O* and H* are used to denote those from the hydroxyl radical, respectively. The average constraint force was measured over a 6.4 ps trajectory with a 0.00025 Å fs−1 growth rate, allowing the R to span from −0.8 Å to 0.8 Å. The free energy profile was obtained from a thermodynamic integration over the defined coordinate R.












