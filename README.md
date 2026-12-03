# LoRaWAN ChMask Decoder

A browser-based HTML and JavaScript prototype for exploring LoRaWAN `LinkADRReq` channel-mask interpretation in US915-like channel plans.

## Features

- Input channel frequencies and bandwidths (125 or 500 kHz)
- Input a 2-byte `ChMask` in on-air byte order
- Select `ChMaskCntl` (0–7)
- Display the interpreted channel-mask bits and selected channel frequencies
- Switch between two historical/specification interpretation modes as implemented in the prototype

## Run locally

Open `index.html` in a browser. No installation, build step, backend, or external dependencies are required.

## Technical status and limitations

**Prototype / reference implementation — not fully validated against the LoRaWAN specifications.**

The original UI focuses on US915-like plans, not all LoRaWAN regions. Its version selector and some `ChMaskCntl` branches contain assumptions that need independent verification against the LoRa Alliance Regional Parameters, including RP002-1.0.4 and RP002-1.0.5. In particular, do not treat the current `ChMaskCntl = 7` warning or the resulting channel list as authoritative. Channel indexes must reflect the device's actual regional channel map; the auto-indexed example is illustrative only.

This code is shared as a development and troubleshooting example, **not** as a production-ready MAC-command validator. Check resulting masks against the applicable regional-parameter revision and device configuration before using them on a live network.

## References

- [LoRa Alliance technical specifications](https://resources.lora-alliance.org/technical-specifications)
- [The Things Network frequency plans](https://www.thethingsnetwork.org/docs/lorawan/frequency-plans/)

## Project contents

- `index.html`: standalone decoder prototype (original behavior preserved)
