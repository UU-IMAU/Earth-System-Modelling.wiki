
# Pre Industrial, Present Day and Future simulations

Last Update: 9 November 2026<br>
Contact Person: Michael Kliphuis (m.kliphuis@uu.nl)



## Low resolution Pre Industrial

|Meta Attributes||
| :------- | :----------- 
|Project|NESSC-PALAEO
|Model version|CESM1_0_5 
|Resolution|`f19g16` (1° ocean/ice and 2° atmosphere/lnd)
|Archive location|`/archive/heydtacc/cesm/cesm1_0_5/`

<details>
  <summary markdown="span">Show simulations</summary>


|Casename |Years|Description | 
| :------- | :----------- | :---|
`b.PI_1pic_f19g16_NESSC_control` | `0001-3000` | Low resolution PI control run with 1x pre industrial concentrations (1pic) of CO2, CH4, N2O and CFKs. Overflows and tidal mixing are off.
`b.PI_2pic_f19g16_NESSC_control` | `3000-4060`| Low resolution PI control run with 2x pre industrial concentrations (2pic) of CO2 and CH4 (and 1pic N2O and CFKs). Overflows and tidal mixing are off. This is a branch run that started from the 3000-01 restart files of  `b.PI_1pic_f19g16_NESSC_control`
`b.PI_4pic_f19g16_NESSC_control`|`0001-2000`|Low resolution PI control run with 4x pre industrial concentrations  (4pic) of CO2 and CH4 (and 1pic N2O and CFKs). Overflows and tidal mixing are off. This run started from NCAR initial conditions (so not! from the restartfiles of 3000-01 of run `b.PI_1pic_f19g16_NESSC_control`).
`b.PI_1pic_f19g16_NESSC_control_restart_ 2500_pi_vdc_overflows_tidal_on`| `2500-3000`| run that was started from the 2500-01 restartfiles of `b.PI_1pic_f19g16_NESSC_control`. Vertical diffusivity constants (vdc) are kept at Pre Industrial values (bckgrnd_vdc1 = 0.16,   bckgrnd_vdc2  = 0) , but now overflows and tidal mixing are on.	
`b.PI_1pic_f19g16_NESSC_control_restart_ 2500_palaeo_vdc_overflows_tidal_off`|`2500-6500`| run that was started from the 2500-01 restartfiles of `b.PI_1pic_f19g16_NESSC_control`. Overflows and tidal mixing are kept off but now vertical diffusivity constants (vdc) are set to the deep time settings (`bckgrnd_vdc1 = 0.524`, `bckgrnd_vdc2 = 0.313`)
</details>


## Low resolution Present Day

|Meta Attributes||
| :------- | :----------- 
|Project|NESSC
|Model version|CESM1_0_4
|Resolution|`f09g16` (1° ocean/ice and 1° atmosphere/lnd)
|Archive location|`/archive/klipdccp/cesm/cesm1.0.4/f09g16/output/`

<details>
  <summary markdown="span">Show simulations</summary>

|Casename |Years|Description | 
| :------- | :----------- | :---|
|`spinup_pd_maxcores_f09_g16`|`0001-0300`|Low resolution present day control run with year 2000 greenhouse gases (CO2, CH4 , N2O and CFKs). Overflows and tidal mixing are on. This run was done in order to compare with the high resolution `spinup_pd_maxcores_f05_t12`
</details>



## High resolution Present Day and Future

|Meta Attributes||
| :------- | :----------- 
|Project|NESSC
|Model version|CESM1_0_4
|Resolution|`f05_t12` (0.1° ocean/ice and 0.5° atmosphere/lnd)
|Archive location|`/archive/klipdccp/cesm/cesm1.0.4/f05_t12/output/`

<details>
  <summary markdown="span">Show simulations</summary>

|Casename |Years|Description | 
| :------- | :----------- | :---|
|`spinup_pd_maxcores_f05_t12`|`0001-0300`|High resolution present day control run with year 2000 greenhouse gases (CO2, CH4 , N2O and CFKs). Overflows and tidal mixing are on.	
|`rcp8.5_co2_f05_t12`|`2000-2100`|High resolution run with CO2 values according to the RCP8.5 scenario. Other greenhouse gases (CH4 , N2O and CFKs) are kept fixed to year 2000 values. This is a so called 'hybrid' run that started from the 0200-01 restart files of `spinup_pd_maxcores_f05_t12`. In contrast to a 'branch' run a hybrid run can be given another startdate (2000)
|`rcp8.5_co2_f05_t12_olga`|2017 and 2100 (1 aug - 10 oct)|High resolution run with CO2 values according to the RCP8.5 scenario. Other greenhouse gases (CH4 , N2O and CFKs) are kept fixed to year 2000 values. This is in fact run `rcp8.5_co2_f05_t12` but this one outputs daily temperature, salinity and velocities on all vertical levels as well as daily sea level pressure and surface winds for the period 1 aug - 10 oct of years 2017 and 2100. This is a branch run that started from the 2017-06 and 2100-06 restart files of `rcp8.5_co2_f05_t12`. The run was done for collegue Olga Kleptsova. 
|`b.e10.B2000_CAM5.f05_t12.pd_control.4xco2.001`|`2000-2050`|High resolution run forced with an instantaneous quadrupling of the CO2 value at year 2000 so with 1568 ppmv.  Other greenhouse gases (CH4 , N2O and CFKs) are kept fixed to year 2000 values. This is a so called 'hybrid' run that started from the 0200-01 restart files of `spinup_pd_maxcores_f05_t12`. In contrast to a 'branch' run a hybrid run can be given another startdate (2000)"	
|`grl_fw_prace_f05_t12`|`0000-0035`|"High resolution present day run with a realistic (approximately 0.1Sv) freshwater flux around Greenland and with year 2000 greenhousegases (CO2, CH4 , N2O and CFKs). Overflows and tidal mixing are on. This is the same run as `spinup_pd_maxcores_f05_t12` but in this run a realistic amount of freshwater belonging to each specific year was dumped, by enhanced runoff around Greenland. The runoff  is distributed in a realistic spatial and temporal pattern around the coast of Greenland inspired by studies of present-day runoff from the Greenland Ice Sheet. The freshwater forcing files were made by collegue Jan Lenaerts. 
</details>



## Ultra high resolution Future

|Meta Attributes|X|
| :------- | :----------- 
|Project| NESSC
|Model version|CESM1_0_4
|Resolution|`f02_t12` (0.1° ocean/ice and 0.25° atmosphere/lnd)
|Performed on|Cartesius (Bull) at SURF, Amsterdam 
|Archive location|`/archive/klipdccp/cesm/cesm1.0.4/f02_t12/output/`

<details>
  <summary markdown="span">Show simulations</summary>


|Casename |Years|Description | # TB
| :------- | :---------------- | :---| :---|
| **2002 ENSEMBLE SIMULATIONS** | | | |
|`b.e10.B_RCP8.5_CO2_CAM5.f02_t12. spinup_from_lowres_2002-01`| <div align="center"> 2002 <br> 1&nbsp;jan&nbsp;-&nbsp;1&nbsp;dec </div>  | Pre '2002 ensemble' spinup simulation: Hybrid simulation using CO₂ concentrations following the RCP8.5 scenario, while other greenhouse gases (CH₄, N₂O and CFCs) are held fixed at year-2000 levels. Branched from the 2002-01 restart files of the lower-resolution RCP8.5 simulation (0.5° atmosphere/land), with the atmospheric and land restart files interpolated to the higher resolution. After a one-year spin-up (2002), the December 2002 restart files were used to initialize an ensemble of five simulations covering dec 2002 – dec 2007. This ensemble reproduces a period of relatively stable El Niño/La Niña conditions at higher atmospheric and land resolution, enabling high-resolution studies of hurricanes. | 0.9	
|`b.e10.B_RCP8.5_CO2_CAM5.f02_t12. started_2002-12.001`| dec 2002 - dec 2012 | Ensemble member 1: First member of a five-member ensemble of ultra-high-resolution simulations (0.25° atmosphere/land), with CO₂ concentrations following the RCP8.5 scenario and other greenhouse gases (CH₄, N₂O and CFCs) held fixed at year-2000 levels. This branch simulation was initialized from the December 2002 restart files of b.e10.B_RCP8.5_CO2_CAM5.f02_t12.spinup_from_lowres_2002-01. | 8.3	
|`b.e10.B_RCP8.5_CO2_CAM5.f02_t12. started_2002-12.002`|dec 2002 - dec 2007 | Ensemble member 2: Second member of a five-member ensemble of ultra-high-resolution simulations (0.25° atmosphere/land), with CO₂ concentrations following the RCP8.5 scenario and other greenhouse gases (CH₄, N₂O and CFCs) held fixed at year-2000 levels. This branch simulation was initialized from the December 2002 restart files of b.e10.B_RCP8.5_CO2_CAM5.f02_t12.spinup_from_lowres_2002-01, with a small perturbation applied to the atmospheric 500 hPa temperature field (December 2 minus December 1). | 3.9	
|`b.e10.B_RCP8.5_CO2_CAM5.f02_t12. started_2002-12.003`|dec 2002 - dec 2007 | Ensemble member 3: Third member of a five-member ensemble of ultra-high-resolution simulations (0.25° atmosphere/land), with CO₂ concentrations following the RCP8.5 scenario and other greenhouse gases (CH₄, N₂O and CFCs) held fixed at year-2000 levels. This branch simulation was initialized from the December 2002 restart files of b.e10.B_RCP8.5_CO2_CAM5.f02_t12.spinup_from_lowres_2002-01, with a small perturbation applied to the atmospheric 500 hPa temperature field (December 3 minus December 1). | 3.8	
|`b.e10.B_RCP8.5_CO2_CAM5.f02_t12. started_2002-12.004`|dec 2002 - dec 2007 | Ensemble member 4: Fourth member of a five-member ensemble of ultra-high-resolution simulations (0.25° atmosphere/land), with CO₂ concentrations following the RCP8.5 scenario and other greenhouse gases (CH₄, N₂O and CFCs) held fixed at year-2000 levels. This branch simulation was initialized from the December 2002 restart files of b.e10.B_RCP8.5_CO2_CAM5.f02_t12.spinup_from_lowres_2002-01, with a small perturbation applied to the atmospheric 500 hPa temperature field (December 4 minus December 1). | 3.8	
|`b.e10.B_RCP8.5_CO2_CAM5.f02_t12. started_2002-12.005`|dec 2002 - dec 2007 | Ensemble member 5: Fifth member of a five-member ensemble of ultra-high-resolution simulations (0.25° atmosphere/land), with CO₂ concentrations following the RCP8.5 scenario and other greenhouse gases (CH₄, N₂O and CFCs) held fixed at year-2000 levels. This branch simulation was initialized from the December 2002 restart files of b.e10.B_RCP8.5_CO2_CAM5.f02_t12.spinup_from_lowres_2002-01, with a small perturbation applied to the atmospheric 500 hPa temperature field (December 5 minus December 1). | 3.9	
| **2092 ENSEMBLE SIMULATIONS** | | | |
|`b.e10.B_RCP8.5_CO2_CAM5.f02_t12. spinup_from_lowres_2092-01`|<div align="center"> 2092 <br> 1&nbsp;jan&nbsp;-&nbsp;1&nbsp;dec </div>  | Pre '2092 ensemble' spinup simulation: Hybrid simulation using CO₂ concentrations following the RCP8.5 scenario, while other greenhouse gases (CH₄, N₂O and CFCs) are held fixed at year-2000 levels. Branched from the 2092-01 restart files of the lower-resolution RCP8.5 simulation (0.5° atmosphere/land), with the atmospheric and land restart files interpolated to the higher resolution. After a one-year spin-up (2092), the December 2092 restart files were used to initialize an ensemble of five simulations covering dec 2092 – dec 2097. This ensemble reproduces a period of relatively stable El Niño/La Niña conditions at higher atmospheric and land resolution, enabling high-resolution studies of hurricanes. | 0.8	
|`b.e10.B_RCP8.5_CO2_CAM5.f02_t12. started_2092-12.001`| dec 2092 - dec 2097 | Ensemble member 1: First member of a five-member ensemble of ultra-high-resolution simulations (0.25° atmosphere/land), with CO₂ concentrations following the RCP8.5 scenario and other greenhouse gases (CH₄, N₂O and CFCs) held fixed at year-2000 levels. This branch simulation was initialized from the December 2092 restart files of b.e10.B_RCP8.5_CO2_CAM5.f02_t12.spinup_from_lowres_2092-01. | 3.9	
|`b.e10.B_RCP8.5_CO2_CAM5.f02_t12. started_2092-12.002`|dec 2092 - dec 2097 | Ensemble member 2: Second member of a five-member ensemble of ultra-high-resolution simulations (0.25° atmosphere/land), with CO₂ concentrations following the RCP8.5 scenario and other greenhouse gases (CH₄, N₂O and CFCs) held fixed at year-2000 levels. This branch simulation was initialized from the December 2092 restart files of b.e10.B_RCP8.5_CO2_CAM5.f02_t12.spinup_from_lowres_2092-01, with a small perturbation applied to the atmospheric 500 hPa temperature field (December 2 minus December 1). | 3.8	
|`b.e10.B_RCP8.5_CO2_CAM5.f02_t12. started_2092-12.003`|dec 2092 - dec 2097 | Ensemble member 3: Third member of a five-member ensemble of ultra-high-resolution simulations (0.25° atmosphere/land), with CO₂ concentrations following the RCP8.5 scenario and other greenhouse gases (CH₄, N₂O and CFCs) held fixed at year-2000 levels. This branch simulation was initialized from the December 2092 restart files of b.e10.B_RCP8.5_CO2_CAM5.f02_t12.spinup_from_lowres_2092-01, with a small perturbation applied to the atmospheric 500 hPa temperature field (December 3 minus December 1). | 4.0	
|`b.e10.B_RCP8.5_CO2_CAM5.f02_t12. started_2092-12.004`|dec 2092 - dec 2097 | Ensemble member 4: Fourth member of a five-member ensemble of ultra-high-resolution simulations (0.25° atmosphere/land), with CO₂ concentrations following the RCP8.5 scenario and other greenhouse gases (CH₄, N₂O and CFCs) held fixed at year-2000 levels. This branch simulation was initialized from the December 2092 restart files of b.e10.B_RCP8.5_CO2_CAM5.f02_t12.spinup_from_lowres_2092-01, with a small perturbation applied to the atmospheric 500 hPa temperature field (December 4 minus December 1). | 3.8	
|`b.e10.B_RCP8.5_CO2_CAM5.f02_t12. started_2092-12.005`|dec 2092 - dec 2097 | Ensemble member 5: Fifth member of a five-member ensemble of ultra-high-resolution simulations (0.25° atmosphere/land), with CO₂ concentrations following the RCP8.5 scenario and other greenhouse gases (CH₄, N₂O and CFCs) held fixed at year-2000 levels. This branch simulation was initialized from the December 2092 restart files of b.e10.B_RCP8.5_CO2_CAM5.f02_t12.spinup_from_lowres_2092-01, with a small perturbation applied to the atmospheric 500 hPa temperature field (December 5 minus December 1). | 3.8	
</details>

## Archive storage overview

| Simulation group | Total storage |
| :--- | ---: |
| Low resolution Pre Industrial | .. TB |
| Low resolution Present Day | .. TB |
| High resolution Present Day and Future | .. TB |
| Ultra high resolution Future | 44.7 TB |
| **Grand Total** | **XXX TB** |





