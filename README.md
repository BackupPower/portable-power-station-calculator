# Portable Power Station Calculator – Runtime & Sizing Logic

This repository documents the basic logic used to estimate real-world runtime and sizing for portable power stations.

Advertised watt-hours (Wh) represent stored battery energy, not usable output. In real-world conditions, usable energy is reduced by inverter efficiency, DC-to-AC conversion losses, internal electronics, and system overhead. In most cases, usable capacity is closer to **70–80% of the nominal rating**.

## Calculation approach

The sizing process follows a simple methodology:

- List all devices to be powered  
- Estimate **average power draw**, not peak values  
- Multiply power (W) by usage time (hours)  
- Apply a realistic efficiency loss factor  

This avoids common mistakes such as oversizing batteries or misinterpreting advertised specifications.

## Use cases

This logic applies to:
- Portable power stations  
- Solar generators  
- Emergency backup systems  
- Off-grid and vehicle-based setups  

The goal is to understand **actual energy needs** before choosing a battery size.

## Interactive version

An interactive calculator implementing the same logic is available here:

https://backuppowerhub.com/portable-power-station-calculator/

This repository is intentionally brand-agnostic and focuses only on the math and physics behind energy usage.
