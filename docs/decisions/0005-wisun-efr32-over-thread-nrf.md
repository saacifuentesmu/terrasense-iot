---
doc-id: TS-ADR-0005
title: ADR-0005 — Wi-SUN at 915 MHz on EFR32FG28, replacing Thread on nRF52840
status: accepted
date: 2026-12-13
---

# ADR-0005 — Wi-SUN at 915 MHz on EFR32FG28, replacing Thread on nRF52840

Supersedes [ADR-0001](0001-nrf-over-esp.md) and [ADR-0004](0004-border-router-platform.md).

## Decision
- **Network:** Wi-SUN FAN 1.1 at 915 MHz. Mains-powered routers (FFN) outside the room
  doors act as concentrators; battery nodes inside the rooms are sleepy leaves (LFN).
- **Nodes:** Silicon Labs **EFR32FG28**, the same chip in concentrators and room nodes,
  on the Silicon Labs Wi-SUN stack (Simplicity SDK).
- **Gateway:** Seeed **reComputer R1000** with an EFR32 radio running Silicon Labs'
  open-source Linux border router (**wsbrd**). It is also the operators' desktop.
- **Unchanged:** CoAP to the bridge, the bridge itself, and the data contract. Wi-SUN is IPv6.

## Context
The site is 9 rooms. The 2.4 GHz Thread plan was set aside to get through the room walls
and to cut node power, and the ESP32-C6 baseline drew too much for battery nodes.
Readings are needed every 30 to 120 minutes, so nodes can sleep almost all the time.

## Options
- **Wi-SUN FAN 1.1 on EFR32FG28 (chosen):** its two node types match the layout, it is IP
  end to end, and Silicon Labs has the best-documented LFN support.
- **TI CC1312R7 / CC1352P7:** familiar, but the TI Wi-SUN release notes read on 2026-12-13
  cover FAN 1.0 only, with no LFN.
- **TI 15.4-Stack:** sleepy nodes, but star only and not IP.
- **Raw sub-GHz 802.15.4 on Zephyr:** no mesh standard, and Zephyr has no Wi-SUN stack.
- **BeaglePlay as gateway:** radio on board, but TI's stack lacks LFN and it is a weaker desktop.

## Consequences
- Firmware moves from Zephyr/NCS to the Silicon Labs SDK. The tools are new to the team.
- Colombia allows free use only in **915 to 928 MHz**, so the stock North America channel
  plan (902 to 928 MHz) cannot be used: channels are limited on the border router and nodes.
  The current power limit and whether nodes need type approval are still to be confirmed.
- A concentrator serves at most 10 sleepy nodes, so node count sets the number of concentrators.
- NET-01, GW-01, the architecture, the test plan and the READMEs still describe Thread and
  must be updated. BLE commissioning (NET-06) is dropped with the nRF.
