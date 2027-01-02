# FabFlex 02 – Shared cooling for a fab and data centre

Nikul Prajapati , M.Sc. Electrical Engineering and Information Technology (Automation), TH Deggendorf.

[View main SCL](FabFlex02_Main.scl) · [Download raw SCL](https://raw.githubusercontent.com/PRAJAPATINIKUL8/Personal-Simens-Tia-Projects/main/02-Shared-Cooling/FabFlex02_Main.scl)

## Project description

This STEP 7 V20 source candidate allocates a limited cooling plant between a semiconductor cleanroom and a data-centre server area. It compares equal allocation with a rule that reserves at least 250 kW for each load and gives the remaining capacity to the fab.

The offline reference model uses a 180-second synthetic demand profile with a demand surge and a 40-second chiller outage. It tracks rack temperature, cleanroom temperature, humidity, pressure, unmet demand, energy and bilingual English/German alarms.

![Offline comparison of equal and fab-priority dispatch](dashboard.png)

![Animated offline replay](replay.gif)

## Offline result

Fab-priority dispatch reduced fab unmet demand from 11.39 kWh to 5.00 kWh. Total unmet demand stayed at 21.44 kWh because the chiller capacity was fully used. Rack temperature excursions were 58 s for equal allocation and 74 s for priority dispatch. Cleanroom temperature excursions were 82 s and 67 s respectively. Estimated energy was 100.10 kWh in both cases.

## Native validation

The images are offline renders from synthetic data. The SCL source was reviewed against the reference model, but STEP 7 V20 compilation and standard S7-PLCSIM V20 execution remain pending.

## Use of AI

AI tools assisted with the simulation, documentation and code review.

Nikul Prajapati , M.Sc. Electrical Engineering and Information Technology (Automation), TH Deggendorf.
