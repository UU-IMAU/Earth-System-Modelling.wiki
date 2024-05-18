The Community Earth System Model (CESM) is the most commonly used Earth System Model at IMAU. 

## Literature 

Standard [Paper](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2019MS001916) describing the most recent CESM release (CESM2).




## Manuals and Documentation  

### General

CESM is maintained by NCAR. 
General overview and documentation is found [here](https://www.cesm.ucar.edu/models/cesm2). 

The discussion forum is found [here](https://bb.cgd.ucar.edu/cesm/). 

A youtube playlist with about 20 presentations from the 2022 CESM tutorial (some general ones, some about specific model components) is [here](https://www.youtube.com/playlist?list=PLsqhY3nFckOE9a6tHliDdeEKIXb78lqSk). 

### Ocean

The Ocean component is the [Parallel Ocean Programme](https://www.cesm.ucar.edu/models/pop) (POP), user guide is [here](https://www2.cesm.ucar.edu/models/cesm1.0/pop2/doc/sci/POPRefManual.pdf). The upcoming CESM3 model will [use another ocean component](https://www.cesm.ucar.edu/models/cesm2/ocean), MOM. 

### Atmosphere

There are two alternative Atmosphere components. 

The [Community Atmosphere Model](https://www.cesm.ucar.edu/models/cam) / CAM is simpler and (much) cheaper to run, with no stratospheric chemistry). User guide is [here](https://ncar.github.io/CAM/doc/build/html/users_guide/).
 
The [Whole Atmosphere Community Climate Model](https://www2.acom.ucar.edu/gcm/waccm) / WACCM has stratospheric chemistry and higher vertical extent. 

Both models are similar in their physics, output etc. At IMAU, mostly CAM is used. 

### Sea Ice

CESM uses the CICE model. Documentation, including a scientific user guide, is [here](https://cice-consortium-cice.readthedocs.io/en/cice6.0.0.alpha/index.html). 


### Coupler

CESM uses a coupler [CIME](https://github.com/ESMCI/cime). A user guide is [here](https://esmci.github.io/cime/versions/master/html/index.html), but unfortunately it gives very little description on the actual physics (e.g., ocean-atmosphere fluxes). A scientific guide of the coupler of a _much_ older CESM version is [here](https://github.com/CICE-Consortium/CICE/blob/main/doc/PDF/KL_NCAR2002.pdf).

## Other useful links 

[List with common output variables](https://www.cesm.ucar.edu/community-projects/lens2/output-variables)