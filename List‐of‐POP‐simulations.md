# Present-day and hosing simulations

Last Update: 31 May 2024<br>
Contact Person: Michael Kliphuis (m.kliphuis@uu.nl)



## High-Res (POP-HR) Present Day

|Meta Attributes||
| :------- | :----------- 
|Projects|SAMOC (Stability of the Atlantic Meridional Ocean Circulation) 
|Model version|pop2.1alpha_jan2005 
|Resolution| 1° ocean
|Archive location|`/archive/klipdccp/pop/pop2.1alpha_jan2005/`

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
