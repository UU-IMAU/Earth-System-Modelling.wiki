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
| &nbsp; | &nbsp; | **`RCP4.5 and 0.18Sv hosing and closed Bering Strait at 2050`**  | &nbsp;
`b.e10.BRCP4.5_CN.f19_g17.`<br>`rcp4.5_start_y2050_branch_y600_closed_bering.001` | `2050-2102` | Low resolution RCP4.5 experiment with a closed Bering Strait. Branched from the RCP4.5 future simulation `b.e10.BRCP4.5_CN.f19_g17.rcp4.5_future_start_500y_after_branch_y600.001` at model year 2050. The simulation continues under RCP4.5 forcing (2006–2100), while maintaining the constant North Atlantic freshwater hosing of 0.18 Sv (600 × 0.0003 Sv). From model year 2050 onward, the Bering Strait is closed to investigate the impact of its closure on the climate system and AMOC evolution under continued greenhouse gas forcing and North Atlantic freshwater hosing. | `0.9`
`b.e10.BRCP4.5_CN.f19_g17.`<br>`rcp4.5_start_y2050_extended_branch_y600_closed_bering.001` | `2100-2200` | `b.e10.BRCP4.5_CN.f19_g17.rcp4.5_start_y2050_branch_y600_closed_bering.001` (previous run) is extended beyond 2100 by maintaining the year-2100 RCP4.5 greenhouse gas concentrations and extending the prescribed aerosol, aerosol deposition, ozone, solar, nitrogen deposition and dynamic vegetation forcing datasets. Where applicable, forcing fields are held at their year-2100 values or repeated cyclically using the final available forcing year. This extension allows investigation of the long-term climate response and AMOC evolution under sustained North Atlantic freshwater hosing and a closed Bering Strait beyond the end of the original RCP4.5 scenario. | `1.7`
| &nbsp; | &nbsp; | **`RCP4.5 and 0.18Sv hosing and closed Bering Strait at 2080`**  | &nbsp;
`b.e10.BRCP4.5_CN.f19_g17.`<br>`rcp4.5_start_y2080_branch_y600_closed_bering.001` | `2080-2104` | Low resolution RCP4.5 experiment with a closed Bering Strait. Branched from the RCP4.5 future simulation `b.e10.BRCP4.5_CN.f19_g17.rcp4.5_future_start_500y_after_branch_y600.001` at model year 2080. The simulation continues under RCP4.5 forcing (2006–2100), while maintaining the constant North Atlantic freshwater hosing of 0.18 Sv (600 × 0.0003 Sv). From model year 2080 onward, the Bering Strait is closed to investigate the impact of its closure on the climate system and AMOC evolution under continued greenhouse gas forcing and North Atlantic freshwater hosing. | `0.45`
`b.e10.BRCP4.5_CN.f19_g17.`<br>`rcp4.5_start_y2080_extended_branch_y600_closed_bering.001` | `2100-2244` | `b.e10.BRCP4.5_CN.f19_g17.rcp4.5_start_y2080_branch_y600_closed_bering.001` (previous run) is extended beyond 2100 by maintaining the year-2100 RCP4.5 greenhouse gas concentrations and extending the prescribed aerosol, aerosol deposition, ozone, solar, nitrogen deposition and dynamic vegetation forcing datasets. Where applicable, forcing fields are held at their year-2100 values or repeated cyclically using the final available forcing year. This extension allows investigation of the long-term climate response and AMOC evolution under sustained North Atlantic freshwater hosing and a closed Bering Strait beyond the end of the original RCP4.5 scenario. | `2.5`
| &nbsp; | &nbsp; | **`RCP8.5 and 0.18Sv hosing and closed Bering Strait at 2050`**  | &nbsp; 
`b.e10.BRCP8.5_CN.f19_g17.`<br>`rcp8.5_start_y2050_branch_y600_closed_bering.001` | `2050-2104` | Low resolution RCP8.5 experiment with a closed Bering Strait. Branched from the RCP8.5 future simulation `b.e10.BRCP8.5_CN.f19_g17.rcp8.5_future_start_500y_after_branch_y600.001` at model year 2050. The simulation continues under RCP8.5 forcing (2006–2100), while maintaining the constant North Atlantic freshwater hosing of 0.18 Sv (600 × 0.0003 Sv). From model year 2050 onward, the Bering Strait is closed to investigate the impact of its closure on the climate system and AMOC evolution under continued greenhouse gas forcing and North Atlantic freshwater hosing. | `0.99`
`b.e10.BRCP8.5_CN.f19_g17.`<br>`rcp8.5_start_y2050_extended_branch_y600_closed_bering.001` | `2100-2205` | `b.e10.BRCP8.5_CN.f19_g17.rcp8.5_start_y2050_branch_y600_closed_bering.001` (previous run) is extended beyond 2100 by maintaining the year-2100 RCP8.5 greenhouse gas concentrations and extending the prescribed aerosol, aerosol deposition, ozone, solar, nitrogen deposition and dynamic vegetation forcing datasets. Where applicable, forcing fields are held at their year-2100 values or repeated cyclically using the final available forcing year. This extension allows investigation of the long-term climate response and AMOC evolution under sustained North Atlantic freshwater hosing and a closed Bering Strait beyond the end of the original RCP8.5 scenario. | `1.8`
| &nbsp; | &nbsp; | **`RCP8.5 and 0.18Sv hosing and closed Bering Strait at 2060 and 2070`**  | &nbsp; 
`b.e10.BRCP8.5_CN.f19_g17.`<br>`rcp8.5_start_y2060_branch_y600_closed_bering.001` | `2060-2104` | Low resolution RCP8.5 experiment with a closed Bering Strait. Branched from the RCP8.5 future simulation `b.e10.BRCP8.5_CN.f19_g17.rcp8.5_future_start_500y_after_branch_y600.001` at model year 2060. The simulation continues under RCP8.5 forcing (2006–2100), while maintaining the constant North Atlantic freshwater hosing of 0.18 Sv (600 × 0.0003 Sv). From model year 2060 onward, the Bering Strait is closed to investigate the impact of its closure on the climate system and AMOC evolution under continued greenhouse gas forcing and North Atlantic freshwater hosing. | `0.81`
`b.e10.BRCP8.5_CN.f19_g17.`<br>`rcp8.5_start_y2070_branch_y600_closed_bering.001` | `2070-2104` | Low resolution RCP8.5 experiment with a closed Bering Strait. Branched from the RCP8.5 future simulation `b.e10.BRCP8.5_CN.f19_g17.rcp8.5_future_start_500y_after_branch_y600.001` at model year 2070. The simulation continues under RCP8.5 forcing (2006–2100), while maintaining the constant North Atlantic freshwater hosing of 0.18 Sv (600 × 0.0003 Sv). From model year 2070 onward, the Bering Strait is closed to investigate the impact of its closure on the climate system and AMOC evolution under continued greenhouse gas forcing and North Atlantic freshwater hosing. | `0.63`
| &nbsp; | &nbsp; | **`RCP8.5 and 0.18Sv hosing and closed Bering Strait at 2080`**  | &nbsp; 
`b.e10.BRCP8.5_CN.f19_g17.`<br>`rcp8.5_start_y2080_branch_y600_closed_bering.001` | `2080-2104` | Low resolution RCP8.5 experiment with a closed Bering Strait. Branched from the RCP8.5 future simulation `b.e10.BRCP8.5_CN.f19_g17.rcp8.5_future_start_500y_after_branch_y600.001` at model year 2080. The simulation continues under RCP8.5 forcing (2006–2100), while maintaining the constant North Atlantic freshwater hosing of 0.18 Sv (600 × 0.0003 Sv). From model year 2080 onward, the Bering Strait is closed to investigate the impact of its closure on the climate system and AMOC evolution under continued greenhouse gas forcing and North Atlantic freshwater hosing. | `0.45` 
`b.e10.BRCP8.5_CN.f19_g17.`<br>`rcp8.5_start_y2080_extended_branch_y600_closed_bering.001` | `2100-2199` | `b.e10.BRCP8.5_CN.f19_g17.rcp8.5_start_y2080_branch_y600_closed_bering.001` (previous run) is extended beyond 2100 by maintaining the year-2100 RCP8.5 greenhouse gas concentrations and extending the prescribed aerosol, aerosol deposition, ozone, solar, nitrogen deposition and dynamic vegetation forcing datasets. Where applicable, forcing fields are held at their year-2100 values or repeated cyclically using the final available forcing year. This extension allows investigation of the long-term climate response and AMOC evolution under sustained North Atlantic freshwater hosing and a closed Bering Strait beyond the end of the original RCP8.5 scenario. | `1.7`
| &nbsp; | &nbsp; | **`RCP8.5 and 0.45Sv hosing and closed Bering Strait at 2050`**  | &nbsp;  
`b.e10.BRCP8.5_CN.f19_g17.`<br>`rcp8.5_start_y2050_branch_y1500_closed_bering.001` | `2050-2104` | Low resolution RCP8.5 experiment with a closed Bering Strait. Branched from the RCP8.5 future simulation `b.e10.BRCP8.5_CN.f19_g17.rcp8.5_future_start_500y_after_branch_y1500.001` at model year 2050. The simulation continues under RCP8.5 forcing (2006–2100), while maintaining the constant North Atlantic freshwater hosing of 0.45 Sv (1500 × 0.0003 Sv). From model year 2050 onward, the Bering Strait is closed to investigate the impact of its closure on the climate system and AMOC evolution under continued greenhouse gas forcing and North Atlantic freshwater hosing. | `0.99`
`b.e10.BRCP8.5_CN.f19_g17.`<br>`rcp8.5_start_y2050_extended_branch_y1500_closed_bering.001` | `2100-2207` | `b.e10.BRCP8.5_CN.f19_g17.rcp8.5_start_y2050_branch_y1500_closed_bering.001` (previous run) is extended beyond 2100 by maintaining the year-2100 RCP8.5 greenhouse gas concentrations and extending the prescribed aerosol, aerosol deposition, ozone, solar, nitrogen deposition and dynamic vegetation forcing datasets. Where applicable, forcing fields are held at their year-2100 values or repeated cyclically using the final available forcing year. This extension allows investigation of the long-term climate response and AMOC evolution under sustained North Atlantic freshwater hosing and a closed Bering Strait beyond the end of the original RCP8.5 scenario. | `1.9`
| &nbsp; | &nbsp; | **`RCP8.5 and 0.45Sv hosing and closed Bering Strait at 2080`**  | &nbsp; 
`b.e10.BRCP8.5_CN.f19_g17.`<br>`rcp8.5_start_y2080_branch_y1500_closed_bering.001` | `2080-2104` | Low resolution RCP8.5 experiment with a closed Bering Strait. Branched from the RCP8.5 future simulation `b.e10.BRCP8.5_CN.f19_g17.rcp8.5_future_start_500y_after_branch_y1500.001` at model year 2080. The simulation continues under RCP8.5 forcing (2006–2100), while maintaining the constant North Atlantic freshwater hosing of 0.45 Sv (1500 × 0.0003 Sv). From model year 2080 onward, the Bering Strait is closed to investigate the impact of its closure on the climate system and AMOC evolution under continued greenhouse gas forcing and North Atlantic freshwater hosing. | `0.45`
`b.e10.BRCP8.5_CN.f19_g17.`<br>`rcp8.5_start_y2080_extended_branch_y1500_closed_bering.001` | `2100-2200` | `b.e10.BRCP8.5_CN.f19_g17.rcp8.5_start_y2080_branch_y1500_closed_bering.001` (previous run) is extended beyond 2100 by maintaining the year-2100 RCP8.5 greenhouse gas concentrations and extending the prescribed aerosol, aerosol deposition, ozone, solar, nitrogen deposition and dynamic vegetation forcing datasets. Where applicable, forcing fields are held at their year-2100 values or repeated cyclically using the final available forcing year. This extension allows investigation of the long-term climate response and AMOC evolution under sustained North Atlantic freshwater hosing and a closed Bering Strait beyond the end of the original RCP8.5 scenario. | `1.7`
| &nbsp; | &nbsp; | &nbsp; | &nbsp;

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
<summary>Show simulations</summary>

<table>
<thead>
<tr>
<th>Casename</th>
<th>Years</th>
<th>Description</th>
<th># TB</th>
</tr>
</thead>
<tbody>
<tr><td></td><td></td><td><b><code>RCP4.5 and 0.18Sv hosing and closed Bering Strait at 2050</code></b></td><td></td></tr>
<tr>
<td>

<code>b.e10.BRCP4.5_CN.</code><br>
<code>f19_g17.rcp4.5_</code><br>
<code>start_y2050_branch_</code><br>
<code>y600_closed_bering.001</code>
</td>
<td><code>2050-2102</code></td>
<td>Low resolution RCP4.5 experiment with a closed Bering Strait. Branched from the RCP4.5 future simulation
<code>b.e10.BRCP4.5_CN.f19_g17.rcp4.5_future_start_500y_after_branch_y600.001</code> at model year 2050. The simulation continues under RCP4.5 forcing (2006–2100), while maintaining the constant North Atlantic freshwater hosing of 0.18 Sv (600 × 0.0003 Sv). From model year 2050 onward, the Bering Strait is closed to investigate the impact of its closure on the climate system and AMOC evolution under continued greenhouse gas forcing and North Atlantic freshwater hosing.</td>
<td><code>0.9</code></td>
</tr>
<tr>
<td>
<code>b.e10.BRCP4.5_CN.</code><br>
<code>f19_g17.rcp4.5_</code><br>
<code>start_y2050_</code><br>
<code>extended_</code><br>
<code>branch_</code><br>
<code>y600_closed_bering.001</code>
</td>
<td><code>2100-2200</code></td>
<td><code>b.e10.BRCP4.5_CN.f19_g17.rcp4.5_start_y2050_branch_y600_closed_bering.001</code> (previous run) is extended beyond 2100 by maintaining the year-2100 RCP4.5 greenhouse gas concentrations and extending the prescribed aerosol, aerosol deposition, ozone, solar, nitrogen deposition and dynamic vegetation forcing datasets. Where applicable, forcing fields are held at their year-2100 values or repeated cyclically using the final available forcing year. This extension allows investigation of the long-term climate response and AMOC evolution under sustained North Atlantic freshwater hosing and a closed Bering Strait beyond the end of the original RCP4.5 scenario.</td>
<td><code>1.7</code></td>
</tr>
<tr><td></td><td></td><td><b><code>RCP4.5 and 0.18Sv hosing and closed Bering Strait at 2080</code></b></td><td></td></tr>
<tr>
<td>
<code>b.e10.BRCP4.5_CN.</code><br>
<code>f19_g17.rcp4.5_</code><br>
<code>start_y2080_branch_</code><br>
<code>y600_closed_bering.001</code>
</td>
<td><code>2080-2104</code></td>
<td>Low resolution RCP4.5 experiment with a closed Bering Strait. Branched from the RCP4.5 future simulation <code>b.e10.BRCP4.5_CN.f19_g17.rcp4.5_future_start_500y_after_branch_y600.001</code> at model year 2080. The simulation continues under RCP4.5 forcing (2006–2100), while maintaining the constant North Atlantic freshwater hosing of 0.18 Sv (600 × 0.0003 Sv). From model year 2080 onward, the Bering Strait is closed to investigate the impact of its closure on the climate system and AMOC evolution under continued greenhouse gas forcing and North Atlantic freshwater hosing.</td>
<td><code>0.45</code></td>
</tr>
<tr>
<td>
<code>b.e10.BRCP4.5_CN.</code><br>
<code>f19_g17.rcp4.5_</code><br>
<code>start_y2080_</code><br>
<code>extended_</code><br>
<code>branch_</code><br>
<code>y600_closed_bering.001</code>
</td>
<td><code>2100-2244</code></td>
<td><code>b.e10.BRCP4.5_CN.f19_g17.rcp4.5_start_y2080_branch_y600_closed_bering.001</code> (previous run) is extended beyond 2100 by maintaining the year-2100 RCP4.5 greenhouse gas concentrations and extending the prescribed aerosol, aerosol deposition, ozone, solar, nitrogen deposition and dynamic vegetation forcing datasets. Where applicable, forcing fields are held at their year-2100 values or repeated cyclically using the final available forcing year. This extension allows investigation of the long-term climate response and AMOC evolution under sustained North Atlantic freshwater hosing and a closed Bering Strait beyond the end of the original RCP4.5 scenario.</td>
<td><code>2.5</code></td>
</tr>
<tr><td></td><td></td><td><b><code>RCP8.5 and 0.18Sv hosing and closed Bering Strait at 2050</code></b></td><td></td></tr>
<tr>
<td>
<code>b.e10.BRCP8.5_CN.</code><br>
<code>f19_g17.rcp8.5_</code><br>
<code>start_y2050_branch_</code><br>
<code>y600_closed_bering.001</code>
</td>
<td><code>2050-2104</code></td>
<td>Low resolution RCP8.5 experiment with a closed Bering Strait. Branched from the RCP8.5 future simulation <code>b.e10.BRCP8.5_CN.f19_g17.rcp8.5_future_start_500y_after_branch_y600.001</code> at model year 2050. The simulation continues under RCP8.5 forcing (2006–2100), while maintaining the constant North Atlantic freshwater hosing of 0.18 Sv (600 × 0.0003 Sv). From model year 2050 onward, the Bering Strait is closed to investigate the impact of its closure on the climate system and AMOC evolution under continued greenhouse gas forcing and North Atlantic freshwater hosing.</td>
<td><code>0.99</code></td>
</tr>
<tr>
<td>
<code>b.e10.BRCP8.5_CN.</code><br>
<code>f19_g17.rcp8.5_</code><br>
<code>start_y2050_</code><br>
<code>extended_</code><br>
<code>branch_</code><br>
<code>y600_closed_bering.001</code>
</td>
<td><code>2100-2205</code></td>
<td><code>b.e10.BRCP8.5_CN.f19_g17.rcp8.5_start_y2050_branch_y600_closed_bering.001</code> (previous run) is extended beyond 2100 by maintaining the year-2100 RCP8.5 greenhouse gas concentrations and extending the prescribed aerosol, aerosol deposition, ozone, solar, nitrogen deposition and dynamic vegetation forcing datasets. Where applicable, forcing fields are held at their year-2100 values or repeated cyclically using the final available forcing year. This extension allows investigation of the long-term climate response and AMOC evolution under sustained North Atlantic freshwater hosing and a closed Bering Strait beyond the end of the original RCP8.5 scenario.</td>
<td><code>1.8</code></td>
</tr>
<tr><td></td><td></td><td><b><code>RCP8.5 and 0.18Sv hosing and closed Bering Strait at 2060 and 2070</code></b></td><td></td></tr>
<tr>
<td>
<code>b.e10.BRCP8.5_CN.</code><br>
<code>f19_g17.rcp8.5_</code><br>
<code>start_y2060_branch_</code><br>
<code>y600_closed_bering.001</code>
</td>
<td><code>2060-2104</code></td>
<td>Low resolution RCP8.5 experiment with a closed Bering Strait. Branched from the RCP8.5 future simulation <code>b.e10.BRCP8.5_CN.f19_g17.rcp8.5_future_start_500y_after_branch_y600.001</code> at model year 2060. The simulation continues under RCP8.5 forcing (2006–2100), while maintaining the constant North Atlantic freshwater hosing of 0.18 Sv (600 × 0.0003 Sv). From model year 2060 onward, the Bering Strait is closed to investigate the impact of its closure on the climate system and AMOC evolution under continued greenhouse gas forcing and North Atlantic freshwater hosing.</td>
<td><code>0.81</code></td>
</tr>
<tr>
<td>
<code>b.e10.BRCP8.5_CN.</code><br>
<code>f19_g17.rcp8.5_</code><br>
<code>start_y2070_branch_</code><br>
<code>y600_closed_bering.001</code>
</td>
<td><code>2070-2104</code></td>
<td>Low resolution RCP8.5 experiment with a closed Bering Strait. Branched from the RCP8.5 future simulation <code>b.e10.BRCP8.5_CN.f19_g17.rcp8.5_future_start_500y_after_branch_y600.001</code> at model year 2070. The simulation continues under RCP8.5 forcing (2006–2100), while maintaining the constant North Atlantic freshwater hosing of 0.18 Sv (600 × 0.0003 Sv). From model year 2070 onward, the Bering Strait is closed to investigate the impact of its closure on the climate system and AMOC evolution under continued greenhouse gas forcing and North Atlantic freshwater hosing.</td>
<td><code>0.63</code></td>
</tr>
<tr><td></td><td></td><td><b><code>RCP8.5 and 0.18Sv hosing and closed Bering Strait at 2080</code></b></td><td></td></tr>
<tr>
<td>
<code>b.e10.BRCP8.5_CN.</code><br>
<code>f19_g17.rcp8.5_</code><br>
<code>start_y2080_branch_</code><br>
<code>y600_closed_bering.001</code>
</td>
<td><code>2080-2104</code></td>
<td>Low resolution RCP8.5 experiment with a closed Bering Strait. Branched from the RCP8.5 future simulation <code>b.e10.BRCP8.5_CN.f19_g17.rcp8.5_future_start_500y_after_branch_y600.001</code> at model year 2080. The simulation continues under RCP8.5 forcing (2006–2100), while maintaining the constant North Atlantic freshwater hosing of 0.18 Sv (600 × 0.0003 Sv). From model year 2080 onward, the Bering Strait is closed to investigate the impact of its closure on the climate system and AMOC evolution under continued greenhouse gas forcing and North Atlantic freshwater hosing.</td>
<td><code>0.45</code></td>
</tr>
<tr>
<td>
<code>b.e10.BRCP8.5_CN.</code><br>
<code>f19_g17.rcp8.5_</code><br>
<code>start_y2080_</code><br>
<code>extended_</code><br>
<code>branch_</code><br>
<code>y600_closed_bering.001</code>
</td>
<td><code>2100-2199</code></td>
<td><code>b.e10.BRCP8.5_CN.f19_g17.rcp8.5_start_y2080_branch_y600_closed_bering.001</code> (previous run) is extended beyond 2100 by maintaining the year-2100 RCP8.5 greenhouse gas concentrations and extending the prescribed aerosol, aerosol deposition, ozone, solar, nitrogen deposition and dynamic vegetation forcing datasets. Where applicable, forcing fields are held at their year-2100 values or repeated cyclically using the final available forcing year. This extension allows investigation of the long-term climate response and AMOC evolution under sustained North Atlantic freshwater hosing and a closed Bering Strait beyond the end of the original RCP8.5 scenario.</td>
<td><code>1.7</code></td>
</tr>
<tr><td></td><td></td><td><b><code>RCP8.5 and 0.45Sv hosing and closed Bering Strait at 2050</code></b></td><td></td></tr>
<tr>
<td>
<code>b.e10.BRCP8.5_CN.</code><br>
<code>f19_g17.rcp8.5_</code><br>
<code>start_y2050_branch_</code><br>
<code>y1500_closed_bering.001</code>
</td>
<td><code>2050-2104</code></td>
<td>Low resolution RCP8.5 experiment with a closed Bering Strait. Branched from the RCP8.5 future simulation <code>b.e10.BRCP8.5_CN.f19_g17.rcp8.5_future_start_500y_after_branch_y1500.001</code> at model year 2050. The simulation continues under RCP8.5 forcing (2006–2100), while maintaining the constant North Atlantic freshwater hosing of 0.45 Sv (1500 × 0.0003 Sv). From model year 2050 onward, the Bering Strait is closed to investigate the impact of its closure on the climate system and AMOC evolution under continued greenhouse gas forcing and North Atlantic freshwater hosing.</td>
<td><code>0.99</code></td>
</tr>
<tr>
<td>
<code>b.e10.BRCP8.5_CN.</code><br>
<code>f19_g17.rcp8.5_</code><br>
<code>start_y2050_</code><br>
<code>extended_</code><br>
<code>branch_</code><br>
<code>y1500_closed_bering.001</code>
</td>
<td><code>2100-2207</code></td>
<td><code>b.e10.BRCP8.5_CN.f19_g17.rcp8.5_start_y2050_branch_y1500_closed_bering.001</code> (previous run) is extended beyond 2100 by maintaining the year-2100 RCP8.5 greenhouse gas concentrations and extending the prescribed aerosol, aerosol deposition, ozone, solar, nitrogen deposition and dynamic vegetation forcing datasets. Where applicable, forcing fields are held at their year-2100 values or repeated cyclically using the final available forcing year. This extension allows investigation of the long-term climate response and AMOC evolution under sustained North Atlantic freshwater hosing and a closed Bering Strait beyond the end of the original RCP8.5 scenario.</td>
<td><code>1.9</code></td>
</tr>
<tr><td></td><td></td><td><b><code>RCP8.5 and 0.45Sv hosing and closed Bering Strait at 2080</code></b></td><td></td></tr>
<tr>
<td>
<code>b.e10.BRCP8.5_CN.</code><br>
<code>f19_g17.rcp8.5_</code><br>
<code>start_y2080_branch_</code><br>
<code>y1500_closed_bering.001</code>
</td>
<td><code>2080-2104</code></td>
<td>Low resolution RCP8.5 experiment with a closed Bering Strait. Branched from the RCP8.5 future simulation <code>b.e10.BRCP8.5_CN.f19_g17.rcp8.5_future_start_500y_after_branch_y1500.001</code> at model year 2080. The simulation continues under RCP8.5 forcing (2006–2100), while maintaining the constant North Atlantic freshwater hosing of 0.45 Sv (1500 × 0.0003 Sv). From model year 2080 onward, the Bering Strait is closed to investigate the impact of its closure on the climate system and AMOC evolution under continued greenhouse gas forcing and North Atlantic freshwater hosing.</td>
<td><code>0.45</code></td>
</tr>
<tr>
<td>
<code>b.e10.BRCP8.5_CN.</code><br>
<code>f19_g17.rcp8.5_</code><br>
<code>start_y2080_</code><br>
<code>extended_</code><br>
<code>branch_</code><br>
<code>y1500_closed_bering.001</code>
</td>
<td><code>2100-2200</code></td>
<td><code>b.e10.BRCP8.5_CN.f19_g17.rcp8.5_start_y2080_branch_y1500_closed_bering.001</code> (previous run) is extended beyond 2100 by maintaining the year-2100 RCP8.5 greenhouse gas concentrations and extending the prescribed aerosol, aerosol deposition, ozone, solar, nitrogen deposition and dynamic vegetation forcing datasets. Where applicable, forcing fields are held at their year-2100 values or repeated cyclically using the final available forcing year. This extension allows investigation of the long-term climate response and AMOC evolution under sustained North Atlantic freshwater hosing and a closed Bering Strait beyond the end of the original RCP8.5 scenario.</td>
<td><code>1.7</code></td>
</tr>
</tbody>
</table>

</details>