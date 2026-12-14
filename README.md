Shadow shield mass optimization in OpenMC

[![DOI](https://zenodo.org/badge/github/1495675494.svg)](https://doi.org/10.5281/zenodo.25173939)

Monte Carlo transport study of a layered tungsten and lithium hydride shadow shield for compact, fast-spectrum space fission reactors inside an NTP spacecraft.
Sweep varies the thickness split and layer ordering at fixed thicknesses, and reports payload dose against shield mass.

Final result: Tungsten-first is victorious on both dose and mass basis at every tested split. LiH first costs ~3x shield mass for equivalent shielding yield.

Requirements: 
OpenMC 0.15.3 or higher
ENDF/B-VIII.0 cross sections, 294K
Python 3.11.0 or higher, with numpy, pandas, matplotlib, and jupyter

Developed and run under WSL2 (Ubuntu) on a Windows 11 OS, using a consumer laptop w/ no dedicated hardware.
OpenMC requires being told where the cross section library is located: export OPENMC_CROSS_SECTIONS=/path/to/endfb-viii.0-hdf5/cross_sections.xml

Notebooks to be ran in this order:
slab_validation.ipynb
neutron_material_comparison.ipynb
gamma_material_comparison.ipynb
double_slab.ipynb
shadowshield3d.ipynb

Results stored:
sweep_3d.pkl - 16 runs covering 4 splits in both orderings, using neutron and photon source terms. ~2-5 minutes to regenerate depending on hardware.
sweep-3d_hi.pkl - 8 high statistics neutron runs, 2 million particles across 20 batches. ~10-25 minutes to regenerate depending on hardware.

License:
MIT. See LICENSE
