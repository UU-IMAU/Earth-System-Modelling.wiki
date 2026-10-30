
# Hosing simulations

Last Update: 30 October 2026<br>
Contact Person: Michael Kliphuis (m.kliphuis@uu.nl)



## Low resolution Pre-Industrial

|Meta Attributes||
| :------- | :----------- 
|Project|TAOC (Tipping of the Atlantic Ocean Circulation)
|Model version|CESM1_0_5 
|Resolution|`f19g16` (1° ocean/ice and 2° atmosphere/lnd)
|Performed on|Snellius (Lenovo) at SURF, Amsterdam 
|Archive location|`/archive/klipdccp/cesm/cesm1_0_5/f19_g17/`

<details>
  <summary markdown="span">Show simulations</summary>

|Casename |Years|Description | Total amount of data
| :------- | :---------------- | :---| :---| 
`b.e10.B1850.f19_g17.qe_hosing.001` | `0001-4400` | Low resolution Pre-Industrial CESM hysteresis experiment. North Atlantic freshwater hosing (20°–50°N) gradually increased by 0.0003 Sv yr⁻¹ (years 1–2200), followed by a gradual decrease at the same rate. The freshwater perturbation was compensated by an opposing virtual salt flux applied throughout the rest of the global ocean (excluding marginal seas), ensuring zero globally integrated net freshwater perturbation. Designed to investigate AMOC hysteresis and recovery. | `123 TB`
`b.e10.B1850.f19_g17.qe_hosing_branched_off_y600.001` | `600-2100`| Low resolution Pre-industrial CESM constant-hosing branch experiment (0.18 Sv). Branched from the quasi-equilibrium hysteresis simulation at model year 600, corresponding to a North Atlantic freshwater forcing of 0.18 Sv. The hosing was subsequently held constant to investigate the statistical equilibrium and stability of the AMOC. The freshwater forcing configuration, including the compensating virtual salt flux, is identical to that of the hysteresis experiment.| `22 TB` 
`b.e10.B1850.f19_g17.qe_hosing_branched_off_y1500.001` | `1500-3000`| Low resolution Pre-industrial CESM constant-hosing branch experiment (0.45 Sv). Branched from the quasi-equilibrium hysteresis simulation at model year 1500, corresponding to a North Atlantic freshwater forcing of 0.45 Sv. The hosing was subsequently held constant to investigate the statistical equilibrium and stability of the AMOC. The freshwater forcing configuration, including the compensating virtual salt flux, is identical to that of the hysteresis experiment.| `27 TB`   
</details>