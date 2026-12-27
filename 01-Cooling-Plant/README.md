# FabFlex 01 · Redundant cooling plant

**[View main SCL](FabFlex01_Main.scl) · [Download raw SCL](https://raw.githubusercontent.com/PRAJAPATINIKUL8/Personal-Simens-Tia-Projects/main/01-Cooling-Plant/FabFlex01_Main.scl)**

27 December 2026 · STEP 7 V20 source candidate · S7-1500 · Educational simulation

**Can pressure control save energy without slowing the transfer to a spare pump?** When pump A tripped as demand rose, both strategies restored verified flow in **1.0 s**. Pressure regulation cut estimated energy by **15.6%** with the same first-stage operating time of 118.2 s.

![Offline comparison of pressure, flow and energy during the transfer](dashboard.png)

## Offline measurements

Each cell gives **regulated / fixed speed** for a matched 120 s synthetic run. Pressure error is the mean absolute deviation from 3 bar across all samples. Energy includes the active pump and both chiller stages. Recovery ends when the flow interlock permits cooling again.

| Case | Pressure error (bar) | Flow proof recovery (s) | Energy (kWh) |
|---|---:|---:|---:|
| Normal | 0.0475 / 1.8605 | — | 1.3590 / 1.6090 |
| Stress | 0.0862 / 1.6990 | — | 1.6441 / 1.8750 |
| Lead trip | 0.0425 / 1.8648 | 1.0 / 1.0 | 1.3528 / 1.6028 |
| Delayed feedback | 0.0475 / 1.8605 | 2.0 / 2.0 | 1.3326 / 1.5826 |
| Feedback timeout | 0.0481 / 1.8677 | 3.0 / 3.0 | 1.3251 / 1.5750 |
| Leak | 0.2797 / 1.7338 | 0.8 / uninterrupted | 1.4038 / 1.6090 |
| Invalid sensor | 2.2666 / 2.7771 | latched off / latched off | 0.2582 / 0.3250 |

The leak exposed a cost of running at reduced speed. Flow briefly fell below threshold, while the fixed-speed pump retained enough margin. Both strategies alarmed on sustained low pressure. The sensor fault shut cooling down, so lower consumption there represents lost service.

![Offline animation showing pump B taking over and flow proof returning](transfer.gif)

## Validation and limits

14 offline runs passed plus interlock and reset checks. SCL reviewed statically. **STEP 7 V20 compilation and standard S7-PLCSIM V20 execution pending.** The source header gives the cyclic call. No live I/O.

The full-speed baseline overpressurizes this synthetic loop. Simplified hydraulics, cubic pump power and constant stage loads exclude thermal performance, equipment cycling constraints and real efficiency curves. Results do not predict site savings. The images are offline renders.

Siemens V20 references · [External source encoding](https://docs.tia.siemens.cloud/r/en-us/v20/creating-and-managing-blocks/using-external-source-files-for-stl-and-scl/basics-of-using-external-source-files) · [Block generation](https://docs.tia.siemens.cloud/r/en-us/v20/creating-and-managing-blocks/using-external-source-files-for-stl-and-scl/generating-blocks-from-external-source-files) · [S7-1500 cyclic interrupts](https://docs.tia.siemens.cloud/r/en-us/v20/functional-description-of-s7-1500-cpus-s7-1500/organization-blocks-s7-1500/setting-parameters-of-organization-blocks-s7-1500/assigning-parameters-to-cyclic-interrupt-obs-s7-1500) · [Standard S7-PLCSIM V20, p. 11 (DE)](https://support.industry.siemens.com/cs/attachments/109976975/S7-PLCSIM_Help_de-DE.pdf#page=11)

Nikul Prajapati , M.Sc. Electrical Engineering and Information Technology (Automation), TH Deggendorf.
