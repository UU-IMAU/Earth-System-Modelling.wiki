# Geo-engineering simulations

Last Update: 11 November 2026<br>
Contact Person: Michael Kliphuis (m.kliphuis@uu.nl)



## Low resolution Stratospheric Aerosol Injection Future

|Meta Attributes||
| :------- | :----------- 
|Project|GEO_CESM - NWO2020.038 (Daniel & Claudia)
|Model version|CESM2_1_3 
|Resolution|`f09g17` (1° ocean/ice and 1° atmosphere/lnd)
|Performed on|Snellius (Lenovo) at SURF, Amsterdam 
|Archive location|`/archive/imau_nwo2025_053/retained_from_NWO2020_038`

<details>
  <summary markdown="span">Show simulations</summary>

|Casename |Years|Description | # TB
| :------- | :--- | :-------------------- | :--- | 
`b.e21.BSSP585cmip6.f09_g17.geo2020.01` | `2020-2057` | Low resolution SAI geoengineering experiment (from 2020). Stratospheric Aerosol Injection (SAI) initiated in 2020 under the SSP5-8.5 scenario, using a temperature-feedback control mechanism to restore and maintain global mean surface temperature (GMST) at pre-industrial levels. SAI deployment is adjusted annually based on the temperature deviation, its cumulative integral and a feedforward term. The integrator is reset when the target temperature is first reached to prevent excessive cooling. | `5.5`
   
</details>

## Low resolution Bering Strait Closure Future

|Meta Attributes||
| :------- | :----------- 
|Project|TAOC (Tipping of the Atlantic Ocean Circulation) - NWO2025.038
|Model version|CESM1_0_5 
|Resolution|`f19g17` (1° ocean/ice and 2° atmosphere/lnd)
|Performed on|Snellius (Lenovo) at SURF, Amsterdam 
|Archive location|`/archive/klipdccp/cesm/cesm1_0_5/f19_g17/output`

<details>
  <summary markdown="span">Show simulations</summary>

|Casename |Years|Description | # TB
| :------- | :---------------- | :---| :---| 
`b.e10.BRCP4.5_CN.f19_g17.rcp4.5_start_`<br>`y2050_branch_y600_closed_bering.001` | `2050-2102` | Low resolution RCP4.5 experiment with a closed Bering Strait. Branched from the RCP4.5 future simulation `b.e10.BRCP4.5_CN.f19_g17.rcp4.5_future_start_500y_after_branch_y600.001` at model year 2050, which originated from the quasi-equilibrium hysteresis experiment at model year 600. The simulation continues under RCP4.5 forcing (2006–2100), while maintaining the constant North Atlantic freshwater hosing of 0.18 Sv (600 × 0.0003 Sv) used in the original hysteresis experiment. From model year 2050 onward, the Bering Strait is closed to investigate the impact of its closure on the climate system and AMOC evolution under continued greenhouse gas forcing and North Atlantic freshwater hosing. | `0.9`
   
</details>