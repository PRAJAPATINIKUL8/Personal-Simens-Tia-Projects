# FabFlex 360 – Redundant cooling plant

Nikul Prajapati , M.Sc. Electrical Engineering and Information Technology (Automation), TH Deggendorf.

[View main SCL](FabFlex01_Main.scl) · [Download raw SCL](https://raw.githubusercontent.com/PRAJAPATINIKUL8/Personal-Simens-Tia-Projects/main/01-Cooling-Plant/FabFlex01_Main.scl)

## Project description

The simulation compares a pressure controller with a fixed-speed pump. Both runs use the same demand profile. When the duty pump trips, the standby pump must restore flow before the chiller can run again.

## Running the PLC simulation

1. Create a fresh STEP 7 V20 project for an S7-1500 supported by S7-PLCSIM V20. Leave OB1 unchanged.
2. Under **External source files**, add `FabFlex01_Main.scl`. Select **Generate blocks from source** to create the data block and function.
3. Add a cyclic interrupt OB in SCL with a 100 ms interval. Its only statement should be `"FF01_Tick"();`.
4. Compile and download to the simulated CPU. Start the CPU in RUN. Set `Enable` in the `FF01` data block to true and monitor `FlowLs`.

These steps are for native validation. The figures below come from the offline model.

## Pump transfer

Both strategies restored flow in 1.0 s. Pressure control reduced estimated energy use by 15.6% during the 120 s trip test.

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

## Testing and limitations

All 14 offline runs passed, along with interlock and reset checks. The SCL source was reviewed. STEP 7 V20 compilation and S7-PLCSIM V20 execution are pending.

The full-speed baseline overpressurizes this synthetic loop. Simplified hydraulics, cubic pump power and constant stage loads exclude thermal performance, equipment cycling constraints and real efficiency curves. Results do not predict site savings. The images are offline renders.

Siemens V20 references · [External source encoding](https://docs.tia.siemens.cloud/r/en-us/v20/creating-and-managing-blocks/using-external-source-files-for-stl-and-scl/basics-of-using-external-source-files) · [Block generation](https://docs.tia.siemens.cloud/r/en-us/v20/creating-and-managing-blocks/using-external-source-files-for-stl-and-scl/generating-blocks-from-external-source-files) · [S7-1500 cyclic interrupts](https://docs.tia.siemens.cloud/r/en-us/v20/functional-description-of-s7-1500-cpus-s7-1500/organization-blocks-s7-1500/setting-parameters-of-organization-blocks-s7-1500/assigning-parameters-to-cyclic-interrupt-obs-s7-1500) · [Standard S7-PLCSIM V20, p. 11 (DE)](https://support.industry.siemens.com/cs/attachments/109976975/S7-PLCSIM_Help_de-DE.pdf#page=11)

## Use of AI

AI tools helped edit this README.
