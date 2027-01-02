# FabFlex 360

Nikul Prajapati , M.Sc. Electrical Engineering and Information Technology (Automation), TH Deggendorf.

## Project description

FabFlex simulates a cooling plant with two pumps. When the duty pump trips, the standby pump has to restore flow before cooling can resume. The simulation compares pressure control with fixed-speed operation under the same load.

## Projects

| No. | Project | Main file | Results |
| --- | --- | --- | --- |
| 01 | [Redundant cooling plant](01-Cooling-Plant/) | [FabFlex01_Main.scl](01-Cooling-Plant/FabFlex01_Main.scl) | [Pump transfer](01-Cooling-Plant/transfer.gif) · [Dashboard](01-Cooling-Plant/dashboard.png) |
| 02 | [Shared cooling for a fab and data centre](02-Shared-Cooling/) | [FabFlex02_Main.scl](02-Shared-Cooling/FabFlex02_Main.scl) | [Dashboard](02-Shared-Cooling/dashboard.png) · [Replay](02-Shared-Cooling/replay.gif) |

## Testing and limitations

In the 120-second pump trip simulation, both controllers restored flow in 1.0 s. Pressure control used an estimated 1.353 kWh against 1.603 kWh at fixed speed. During a separate leak test, the pressure controller lost confirmed flow for 0.8 s while the fixed-speed pump maintained it.

These results come from the offline model. The SCL source has been reviewed. Compilation in STEP 7 V20 and testing in S7-PLCSIM V20 are pending.

## Use of AI

AI tools helped edit this README.
