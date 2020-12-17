This page lists most of the CESM simulations that have been performed at IMAU in recent years.

Last Update: 17 December 2020<br>
Contact Person: Michael Kliphuis (m.kliphuis@uu.nl)




## Low-Res (LR) Pre-Industrial

|Meta Attributes||
| :------- | :----------- 
|Project|NESSC-PALAEO
|Model version|CESM1_0_5 
|Resolution|`f19g16` (1° ocean/ice and 2° atmosphere/lnd)
|Archive location|`/archive/heydtacc/cesm/cesm1_0_5/`

|Casename |Years|Description | 
| :------- | :----------- | :---|
`b.PI_1pic_f19g16_NESSC_control` | `0001-3000` | Low resolution PI control run with 1x pre industrial concentrations (1pic) of CO2, CH4, N2O and CFKs. Overflows and tidal mixing are off.
`b.PI_2pic_f19g16_NESSC_control` | `3000-4060`| Low resolution PI control run with 2x pre industrial concentrations (2pic) of CO2 and CH4 (and 1pic N2O and CFKs). Overflows and tidal mixing are off. This is a branch run that started from the 3000-01 restart files of  `b.PI_1pic_f19g16_NESSC_control`
`b.PI_4pic_f19g16_NESSC_control`|`0001-2000`|Low resolution PI control run with 4x pre industrial concentrations  (4pic) of CO2 and CH4 (and 1pic N2O and CFKs). Overflows and tidal mixing are off. This run started from NCAR initial conditions (so not! from the restartfiles of 3000-01 of run `b.PI_1pic_f19g16_NESSC_control`).
`b.PI_1pic_f19g16_NESSC_control_restart_ 2500_pi_vdc_overflows_tidal_on`| `2500-3000`| run that was started from the 2500-01 restartfiles of `b.PI_1pic_f19g16_NESSC_control`. Vertical diffusivity constants (vdc) are kept at Pre Industrial values (bckgrnd_vdc1 = 0.16,   bckgrnd_vdc2  = 0) , but now overflows and tidal mixing are on.	
`b.PI_1pic_f19g16_NESSC_control_restart_ 2500_palaeo_vdc_overflows_tidal_off`|`2500-3000`| run that was started from the 2500-01 restartfiles of `b.PI_1pic_f19g16_NESSC_control`. Overflows and tidal mixing are kept off but now vertical diffusivity constants (vdc) are set to the deep time settings (`bckgrnd_vdc1 = 0.524`, `bckgrnd_vdc2 = 0.313`)





## Low-Res (LR) Present-Day

|Meta Attributes||
| :------- | :----------- 
|Project|NESSC
|Model version|CESM1_0_4
|Resolution|`f09g16` (1° ocean/ice and 1° atmosphere/lnd)
|Archive location|`/archive/klipdccp/cesm/cesm1.0.4/f09g16/output/`

|Casename |Years|Description | 
| :------- | :----------- | :---|
|`spinup_pd_maxcores_f09_g16`|`0001-0300`|Low resolution present day control run with year 2000 greenhouse gases (CO2, CH4 , N2O and CFKs). Overflows and tidal mixing are on. This run was done in order to compare with the high resolution `spinup_pd_maxcores_f05_t12`



## Low-Res (LR) Pliocene

|Meta Attributes||
| :------- | :----------- 
|Project|PLIOMIP2
|Model version|CESM1_0_5, adapted for Pliocene by M. Kliphuis
|Resolution|`f19g16` (1° ocean/ice and 2° atmosphere/lnd)
|Archive location|`/archive/heydtacc/cesm/cesm1_0_5/f19g16/output/`

|Casename|Years|Description | 
| :------- | :----------- | :---|
|`b.PLIO_5Ma_Eoi400_f19g16_NESSC_control`|`0001-2048`|Low resolution Pliocene run with 400 ppmv CO2 and pliocene values for: CH4 (791 ppbv),  N2O (275.68 ppbv) and CFKs (f11: 12.48 pptv and f12: 0 pptv). All initial and boundary conditions are described in this paper: `https://www.clim-past.net/12/663/2016/`
|`b.PLIO_5Ma_Eoi280_f19g16_NESSC_control`|`2000-3000`|Low resolution Pliocene run with 280 ppmv CO2 and pliocene values for: CH4 (791 ppbv),  N2O (275.68 ppbv) and CFKs (f11: 12.48 pptv and f12: 0 pptv). All initial and boundary conditions are described in this paper: `https://www.clim-past.net/12/663/2016/`. This is a branch run that started from the 2000-01 restart files of  `b.PLIO_5Ma_Eoi400_f19g16_NESSC_control`
|`b.PLIO_5Ma_Eoi560_f19g16_NESSC_control`|`2000-3000`|Low resolution Pliocene run with 560 ppmv CO2 and pliocene values for: CH4 (791 ppbv),  N2O (275.68 ppbv) and CFKs (f11: 12.48 pptv and f12: 0 pptv). All initial and boundary conditions are described in this paper: `https://www.clim-past.net/12/663/2016/`. This is a branch run that started from the 2000-01 restart files of  `b.PLIO_5Ma_Eoi400_f19g16_NESSC_control` 
|`b.PLIO_5Ma_xpic_f19g16_NESSC_control`|||
|`pliomip2_data_for_server_leeds`||Extracted fields from our Pliocene runs Eoi280, Eoi400, Eoi560 and pre-industrial run  E280 which were needed by the pliomip community and put on a server in Leeds	see Eoi280, Eoi400, Eoi560 and E280 runs







## Low-Res (LR) Oligocene 30Ma

|Meta Attributes||
| :------- | :----------- 
|Project|NESSC-PALAEO
|Model version|CESM1_0_5, adapted for Oligocene by M. Kliphuis
|Resolution|`f19g16` (1° ocean/ice and 2° atmosphere/lnd)
|Archive location|`/archive/heydtacc/cesm/cesm1_0_5/f19g16/output`

|Casename|Years|Description | 
| :------- | :----------- | :---|
`b.EO_30Ma_paleomag_1pic_f19g16_NESSC_control`|`1800-4800`|Low resolution Oligocene run with 1x pre industrial concentrations (1pic) of CO2, CH4, N2O and CFKs). This is a branch run that started from the 1800-01 restart files of  run `b.EO_30Ma_paleomag_2pic_f19g16_NESSC_control`	
|`b.EO_30Ma_paleomag_2pic_f19g16_NESSC_control`|`0001-3000`|Low resolution Oligocene run with 2x pre industrial concentrations (2pic) of CO2 and CH4 (and 1pic N2O and CFKs).
|`b.EO_30Ma_paleomag_2pic_f19g16_NESSC_control_MOC`|`1800-3000`|Low resolution Oligocene run with 2x pre industrial concentrations (2pic) of CO2 and CH4 (and 1pic N2O and CFKs). This is a branch run that started from the 1800-01 restart files of  run `b.EO_30Ma_paleomag_2pic_f19g16_NESSC_control`. However in this MOC run we subtract 0.5 Sv of freshwater in a region above 45N in the “North Pacific” in order to try to get the MOC in another state. The same amount of freshwater is added in every ocean in the rest of the world below 45N the region to make sure the salt budget is closed. This was done for years 1800-1925. After that the run was continued with the normal freshwater forcing.




## Low-Res (LR) Eocene 38Ma

|Meta Attributes||
| :------- | :----------- 
|Project|NESSC-PALAEO
|Model version|CESM1_0_5, adapted for Eocene by M. Kliphuis
|Resolution|`f19g16` (1° ocean/ice and 2° atmosphere/lnd)
|Archive location|`/archive/heydtacc/cesm/cesm1_0_5/f19g16/output`

|Casename|Years|Description | 
| :------- | :----------- | :---|
|`b.EO_38Ma_paleomag_2pic_f19g16_NESSC_control`|`0001-3000`|Low resolution  late Eocene (38 Ma) run with 2x pre industrial concentrations (2pic) of CO2 and CH4 (and 1pic N2O and CFKs). After the run was done we found out that the vegetation was wrong. The correct run is `b.EO_38Ma_paleomag_2pic_f19g16_NESSC_control_correct_veg_final`
|`b.EO_38Ma_paleomag_2pic_f19g16_NESSC_control_correct_veg`|`0001-2800`|Low resolution  late Eocene (38 Ma) run with 2x pre industrial concentrations (2pic) of CO2 and CH4 (and 1pic N2O and CFKs). Unfortunately the vegetation in this run is  wrong again. There was a hidden statement in the code that converted a certain biome to glaciers in the tropics! Can be interesting for analyzing though. The correct run is `b.EO_38Ma_paleomag_2pic_f19g16_NESSC_control_correct_veg_final`
|`b.EO_38Ma_paleomag_2pic_f19g16_NESSC_control_correct_veg_final`|`0001-0600`|Low resolution  late Eocene (38 Ma) run with 2x pre industrial concentrations (2pic) of CO2 and CH4 (and 1pic N2O and CFKs). Now finally correct.	
|`b.EO_38Ma_paleomag_4pic_f19g16_NESSC_control`|`0001-4000`|Low resolution  late Eocene (38 Ma) run with 4x pre industrial concentrations (4pic) of CO2 and CH4 (and 1pic N2O and CFKs). After the run was done we found out that the vegetation was wrong. The correct run is `b.EO_38Ma_paleomag_4pic_f19g16_NESSC_control_correct_veg_final` 
|`b.EO_38Ma_paleomag_4pic_f19g16_NESSC_control_correct_veg`||Low resolution  late Eocene (38 Ma) run with 4x pre industrial concentrations (4pic) of CO2 and CH4 (and 1pic N2O and CFKs). Unfortunately the vegetation in this run is  wrong again. There was a hidden statement in the code that converted a certain biome to glaciers in the tropics! Can be interesting for analyzing though. The correct run is `b.EO_38Ma_paleomag_4pic_f19g16_NESSC_control_correct_veg_final`
|`b.EO_38Ma_paleomag_4pic_f19g16_NESSC_control_correct_veg_final`|`0001-0600`|Low resolution  late Eocene (38 Ma) run with 4x pre industrial concentrations (4pic) of CO2 and CH4 (and 1pic N2O and CFKs). Now finally correct.	


