---
title: "800VDC Brushless Fans: 2026 Technical Requirements"
description: "An 800VDC brushless fan draws straight from the HVDC bus, so nothing steps down. What a 2026-spec unit must survive against: insulation, PD, EMC and derating."
layout: kb
---

# 800VDC Brushless Fans: 2026 Technical Requirements

Every platform that moves to an 800V DC bus runs into the same arithmetic. Doubling the voltage halves the current for the same power, so the copper shrinks — but the heat that has to be removed does not shrink with it. Power density goes up, and the cooling hardware has to follow the bus into the high-voltage domain instead of sitting behind a converter.

That is the whole case for an 800VDC brushless fan. It is not a fan with a higher voltage label on it. It is a fan whose electronics are designed to live on a 460–800 VDC link, with the insulation, the switching devices and the comms stack that the link implies.

This guide sets out what changed in 2026, the requirements a high-voltage fan specification now has to pin down, and how the three frames in the [800VDC axial fan series](https://en.sunxfan.com/en/products/series/800vdc-axial-fan/) map onto those requirements.

## What actually changes when the bus goes to 800VDC

Three things, and they cascade.

**The conversion stage disappears.** An ordinary 24V or 48V fan needs an AC-DC supply or a DC-DC converter to exist between the traction bus and the fan. That stage costs roughly 2–5 % of the power it passes, occupies volume, adds a thermal path of its own, and introduces a failure mode. Feeding the fan from the link directly removes all four.

**The fan enters the hazardous-voltage regime.** 800 VDC is more than ten times the 60 VDC ceiling for SELV/ELV under IEC 61140. Every clearance, every creepage distance, every connector and every test in the qualification plan changes class. This is the part that most first-generation 800V designs under-specify.

**Telemetry becomes mandatory rather than nice.** At hundreds of kilowatts the thermal load moves on the timescale of the switching devices underneath it. A fan that can only be told what to do, and cannot report what it is doing, leaves the control loop open at exactly the moment it matters.

## 1. Direct DC-link drive: where the savings actually come from

### Weight and volume

In an eVTOL or a hydrogen truck, a DC-DC converter rated for a kilowatt of fan load is a kilogram-scale object with its own heatsink, its own EMC filter and its own enclosure. Remove it and the saving is not just its mass — it is the mounting structure, the cooling provision and the harness that fed it. The [ARIDGE-A868 eVTOL fan package](https://en.sunxfan.com/en/blog/sunxfan-800vdc-ec-axial-fan-aridge-a868/) is the worked example: the fan hangs on the airframe's high-voltage bus and there is no intermediate stage to justify.

### Loss and uptime

Conversion loss is the obvious saving. The less obvious one is ride-through. On an energy-storage or telecom site, a fan powered through a converter from the AC side stops when the AC side stops. A fan tied to the battery bus keeps running while the site is islanded — which is precisely when the cabinet is hottest and the thermal event is most expensive. That distinction is set out in the [48VDC vs 800VDC cabinet cooling comparison](https://en.sunxfan.com/en/guides/48vdc-vs-800vdc-telecom-cabinet-fan-selection-guide/), together with the honest limit of the architecture: inside a terminal cabinet, boards still step 800V down to 48V, so a direct-drive fan mainly serves the power-conversion hardware itself rather than the whole cabinet.

### Where the efficiency claim should be measured

Judge the architecture on system-level specific fan power, not on motor efficiency in isolation. The metric and its calculation are covered in the [SFP guide](https://en.sunxfan.com/en/guides/sfp-specific-fan-power/); applied to 800VDC hardware the point is that the stage you deleted is worth more than the few points of motor efficiency you might chase inside the fan.

## 2. The 2026 requirement set

This is the checklist to put in front of any supplier. Ten items, each of which is a hard input to the design rather than a preference.

| # | Requirement | What to pin down | Governing reference |
|---|---|---|---|
| 1 | Input window and transients | Continuous range, plus the transient ceiling the bus can reach | Customer bus specification |
| 2 | Insulation coordination | Clearance and creepage table, pollution degree, overvoltage category | IEC 60664-1 |
| 3 | Dielectric withstand | Routine test level stated as a number | IEC 61800-5-1 |
| 4 | Partial discharge | PDIV against bus voltage, Type I qualification report | IEC 60034-18-41 |
| 5 | Touch safety and ingress | IP grade with agreed test conditions; interlock provision | IEC 60529, IEC 61140 |
| 6 | EMC | Emission and immunity class; filter integrated or external | IEC 61800-3, CISPR 11 |
| 7 | Thermal derating | Current against ambient and against altitude | Vendor curve |
| 8 | Telemetry | Bus, protocol, cycle time, diagnostic set | ISO 11898-2, ISO 11898-1 |
| 9 | Mechanical | Vibration and shock spectrum, mounting orientation, bearing life | ISO 16750-3 |
| 10 | Functional safety | Fan role in the thermal safety case, stall and over-temperature flags | ISO 26262 where applicable |

### 2.1 The input window is not the nominal voltage

An 800V bus is not 800V for very long. A traction bus swings with state of charge, a charger bus sags under load, and a regenerating inverter can push it well above nominal. The specification has to state the continuous window and the transient ceiling separately, because they drive different parts of the design: the window sets the control range, the ceiling sets the voltage class of the switching devices and the capacitor bank.

The three frames in the current [800VDC axial fan range](https://en.sunxfan.com/en/products/series/800vdc-axial-fan/) span 420–800 VDC across their windows, which is what makes a single part number usable across storage, fuel-cell, rail and HVDC data-centre buses whose nominal voltages are all different. Where a bus can reach 1000V or 1500V, the frame is not the right frame — the insulation distances are wrong, not just the control range.

### 2.2 Insulation coordination is where first attempts fail

IEC 60664-1 governs. For a fan inside a filtered industrial enclosure, pollution degree 2 is the usual assumption, and the overvoltage category has to be agreed with the system integrator rather than assumed. Two consequences follow immediately:

- Clearance and creepage are functions of the working voltage and the pollution degree, so an 800V design cannot reuse the geometry of a 48V design at a higher test voltage.
- Above 2 000 m the standard requires enlarged clearances, and manufacturers conventionally derate current from 1 000 m at roughly 1 % per additional 100 m. Ask for the curve; do not infer it.

### 2.3 Partial discharge, and why SiC makes it urgent

An 800V link routed through SiC devices produces switching edges measured in kilovolts per microsecond. Those edges stress the winding insulation repeatedly, and the failure mechanism is partial discharge inside voids, not simple breakdown. IEC 60034-18-41 defines the Type I insulation system qualification for exactly this case: the insulation must be PD-free at the working voltage, with margin.

The number to request is the partial-discharge inception voltage, together with the qualification report. A pass stamp is not evidence; a PDIV figure against a stated bus voltage is.

### 2.4 Touch safety, ingress and DC breaking

Because 800VDC is hazardous live, three things follow that are easy to forget:

- **IP grade has a floor.** IP2X at minimum for anything an adult finger can reach; the working frames in this range are built to IP68 so that the enclosure, not the installer's glove, provides the barrier.
- **Breaking devices must be DC-rated.** A DC arc has no zero crossing to extinguish it, so an AC-rated fuse or breaker is not a substitute.
- **Inrush has to be managed.** The bus capacitance behind an 800V link delivers a large current step at connection; pre-charge or inrush limiting belongs in the specification, not in the field.

Condensation is separate from ingress protection. A sealed motor switched on in humid air can condense internally regardless of its IP number, so the requirement should say how that is handled — breather membrane, encapsulation, or an agreed dew-point limit.

### 2.5 EMC: the fan is now inside the noisy net

When the fan sits on the same DC link as the main converter, it stops being an isolated load downstream of a filter. IEC 61800-3 defines the emission and immunity classes for drive systems; CISPR 11 provides the industrial emission limits. For vehicle programmes, UN ECE R10 and CISPR 25 replace them. The question to ask is not "is it compliant" but "at which class, and is the filter inside the fan or in my cabinet".

### 2.6 Thermal derating has two axes

Current derates against ambient temperature and, separately, against altitude, because thinner air removes heat less effectively. A datasheet that quotes a single ambient figure without a derating curve is incomplete for a high-voltage design. The working frames state their ambient windows explicitly — from −15 °C to +60 °C on the compact 200 mm frame, and from −40 °C to +85 °C on the 305 mm frame — and the derating curve should be requested alongside them.

Over-temperature protection belongs in the same conversation. The larger frame trips at 110 ± 5 °C, which is a protection floor, not a design point: the fan should be sized so that the trip is never reached in normal duty.

### 2.7 CAN FD is the practical floor for telemetry

ISO 11898-2 defines the physical layer, ISO 11898-1:2015 the protocol. CAN FD carries a 64-byte payload instead of 8, with a 17- or 21-bit CRC, and a data phase that reaches 5 Mbit/s under the ISO specification (8 Mbit/s in non-ISO implementations). Practically, that means one frame can carry speed, bus voltage, current, temperature and fault flags rather than a register poll per value.

The frames in this range expose CAN 2.0 and CAN FD, and the compact 200 mm frame additionally accepts 0-10V or PWM as an analogue fallback for when the supervisory bus is unavailable. Sensible control uses both: the bus for telemetry and duty-point commands, the analogue input as the degraded-mode path.

### 2.8 Mechanics: vibration, orientation and bearing life

On a vehicle or a train the fan sees the road or the rail, not a plant room floor. ISO 16750-3 is the reference for road-vehicle mechanical loads; the random-vibration and shock spectrum must be written into the specification rather than left to the mounting bracket. Bearing life then has to be stated at the actual operating temperature, not at a nominal 40 °C, because grease life falls steeply with temperature.

## 3. Three frames, and what each one is for

All three share the same electrical architecture — sensorless sinusoidal field-oriented control, CAN 2.0 and CAN FD, IP68 enclosure, ball bearings, glass-filled PA impeller — and differ in frame size and duty point.

| Model | Bus input | Airflow | Max static pressure | Power | Speed | Noise | Ambient |
|---|---|---|---|---|---|---|---|
| [AG200A-D092BA-01](https://en.sunxfan.com/en/products/ag200a-d092ba-01/) | 460–800 VDC | 1 950 m³/h | 1 550 Pa | 800 W | 7 500 r/min | 83 dB(A) | −15…+60 °C |
| [AG305A-D092BA-Y1](https://en.sunxfan.com/en/products/ag305a-d092ba-y1/) | 480–650 VDC | 4 000 m³/h | 750 Pa | 1 200 W | — | — | −40…+85 °C |
| [AG400A-D092BA-02](https://en.sunxfan.com/en/products/ag400a-d092ba-02/) | 420–750 VDC | 9 000 m³/h | 850 Pa | 1 500 W | 3 500 r/min | 75 dB(A) | −40…+65 °C |

The read across the table is straightforward. The 200 mm frame is the pressure machine: 1 550 Pa at 7 500 r/min suits dense cold plates, tight fin stacks and electronics that need a high-velocity jet rather than bulk airflow. It is also the lightest of the three, which is why it appears in weight-critical airframe work.

The 305 mm frame trades pressure for volume and buys the widest ambient window, −40 °C to +85 °C, which is the frame for equipment rooms that are not climate-controlled. The 400 mm frame is the bulk mover at 9 000 m³/h for dry coolers, cooling towers and condenser banks, where the constraint is total airflow across a large coil face rather than pressure.

Where the three sit in the wider catalogue — axial frames against the [centrifugal families](https://en.sunxfan.com/en/products/axial-fans/) — matters for selection: above roughly 1 500 Pa the axial architecture runs out of runway and a centrifugal frame becomes the better answer regardless of the bus voltage.

## 4. Where the architecture fits

The application logic is the same in each case: a high-voltage DC bus already exists, and the cooling load is on it.

- **Battery energy storage and dry coolers.** The 500–800 VDC cluster bus powers the fan directly; the CDU and dry-cooler loops reject heat for the whole container. See the [data centre cooling fan guide](https://en.sunxfan.com/en/guides/data-center-cooling-fans-ec-centrifugal-blowers/) for the loop-level context and the [data centre cooling hub](https://en.sunxfan.com/en/applications/data-center-cooling/) for the frame selection.
- **Hydrogen fuel cells.** A PEMFC stack is temperature-sensitive and load-sensitive at the same time, so the fan's transient response, not its steady-state efficiency, sets the control quality.
- **Rail traction and auxiliary converters.** The intermediate DC link sits around 600–750V, which is inside the window without any conversion. The [rail vehicle cooling hub](https://en.sunxfan.com/en/applications/rail-vehicle-cooling/) collects the frame choices.
- **800V HVDC data centres.** The move from 240/330 VDC to 800 VDC is driven by copper loss; the outdoor dry-cooler fans are where the bus reaches the fan directly.
- **Telecom and edge sites.** Remote powering at 800VDC exists mainly to cut line loss, and the fan serves the power-conversion hardware. The [telecom and ICT hub](https://en.sunxfan.com/en/applications/telecom-ict/) covers that architecture.
- **Commercial refrigeration.** Condensers and dry coolers with a DC bus are a natural fit; the [refrigeration hub](https://en.sunxfan.com/en/applications/refrigeration/) has the selection paths.

For the underlying motor and control technology, the [EC fan technology hub](https://en.sunxfan.com/en/technologies/ec-fans/) covers the permanent-magnet machine, the integrated drive and the speed-control stack that all of the above rely on.

## 5. What to put in the RFQ

A short list that separates a real 800VDC offering from a 48V fan with a new label:

1. Continuous input window and the transient ceiling, as two separate numbers.
2. Clearance and creepage table to IEC 60664-1, with the pollution degree and altitude it assumes.
3. Routine dielectric test level to IEC 61800-5-1, stated as a voltage.
4. PDIV at working voltage, plus the IEC 60034-18-41 Type I qualification report.
5. IP grade with the agreed test conditions, and the condensation strategy.
6. EMC class to IEC 61800-3 or CISPR 11, and whether the filter is inside the fan.
7. Current derating curves against both ambient temperature and altitude.
8. CAN protocol, cycle time and the full diagnostic set, plus the analogue fallback if you need one.
9. Vibration and shock spectrum, mounting orientation, and bearing life at the real operating temperature.
10. The fan's role in the thermal safety case, with stall and over-temperature flags documented.

## Bottom Line

The 800VDC fan is a small component with a large architectural consequence: it lets the cooling load live on the same bus as the power stage, and it forces the specification into the hazardous-voltage discipline that the rest of an 800V platform already lives in.

Choose it on the four numbers that actually constrain the system — the input window, the insulation evidence, the derating curve and the telemetry set. Everything else, including which of the three frames fits, follows from those.

**Need the 460–800 VDC option for a specific bus?** Send the continuous window, the transient ceiling and the duty point, and the engineering team will match the frame and return the insulation and derating documentation with it.

---

Source: [https://en.sunxfan.com/en/guides/why-800vdc-brushless-fans-are-the-new-standard-for-megawatt-high-voltage-thermal-management/](https://en.sunxfan.com/en/guides/why-800vdc-brushless-fans-are-the-new-standard-for-megawatt-high-voltage-thermal-management/)

_Last updated: 2026-12-16_
