---
title: "How to Read a Fan Model Code (BC, EC, DC, AC)"
description: "Fan model codes explained: what BC, DG, SF, AF and CF mean, why EC225 and BC225A-E092D1-02 are the same fan, and how to read the voltage and version suffixes."
layout: kb
---

# How to Read a Fan Model Code (BC, EC, DC, AC)

When a customer asks for an "EC225" and our catalogue lists a "BC225A-E092D1-02", both are correct. They are two naming systems for one fan: the trade shorthand that describes what the fan is, and the ordering code that describes exactly which configuration to build.

## Two naming systems, one fan

The **shorthand** is what the market uses: motor type plus impeller diameter. `EC225` means an EC motor driving a 225 mm impeller. Change the motor and it becomes `DC225` or `AC225`; change the impeller diameter and it becomes `EC250` or `EC175`. It is compact, it is how engineers talk on site, and it is what many buyers type into a search box.

The **ordering code** is what the factory uses: series, frame, motor, then the configuration block. `BC225A` tells us the impeller family and the frame; `E092D1-02` tells us the motor platform, voltage, control variant and revision. Two fans can look identical and still carry different suffixes.

## What the letters mean

| Prefix | Impeller / construction | Typical duty |
|---|---|---|
| BC | Backward-curved centrifugal | High static pressure, quiet, HVAC and heat pumps |
| BF | Backward-inclined centrifugal | Similar to BC, flatter blade angle |
| DG | Single-inlet centrifugal | Compact, high pressure in a tight cabinet |
| SF | Double-inlet (SISW / DIDW) centrifugal blower | High airflow in a narrow footprint |
| CF | In-line duct fan unit | Duct-mounted ventilation |
| AF / AS / AG | Axial fan, guard / guard-ring / flanged | High airflow at low pressure |

The motor letter follows the frame letter: **A = AC**, **D = DC**, **E = EC**. Everything after the hyphen is the configuration block.

## What the numbers mean

`BC225A-E092D1-02` reads as: BC series, 225 mm impeller, A frame, EC motor, configuration E092D1, revision 02. The impeller diameter is a real dimension — it sets the fan's footprint and the inlet clearance the installation needs.

Because the impeller and housing are shared, a single mechanical cut-out accepts the AC, DC and EC versions of the same frame. That is why the BC225 platform is offered in nine models spanning 1,020 to 1,420 m³/h at up to 690 Pa: the electrical scheme changes, the bolt pattern does not.

## How to specify a fan without ambiguity

1. Start from the duty: airflow in m³/h and static pressure in Pa at the real system resistance.
2. Choose the motor technology: EC for variable-speed efficiency, DC where only a DC bus is available, AC where the control is a simple switch.
3. Confirm the supply: 115 V or 230 V AC, 24 / 48 / 310 V DC, or a 460–800 V DC bus.
4. Quote the full ordering code, and state the control interface you need if the suffix allows more than one.

If you only know the shorthand — "I need an EC225 at about 1,400 m³/h" — that is enough to start. Tell us the airflow, static pressure and supply, and we will confirm which suffix matches.

---

Source: [https://en.sunxfan.com/en/guides/sunxfan-fan-model-code-explained/](https://en.sunxfan.com/en/guides/sunxfan-fan-model-code-explained/)

_Last updated: 2026-12-16_
