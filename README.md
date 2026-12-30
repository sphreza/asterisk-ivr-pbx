# Asterisk IVR & PBX System

**English** | [فارسی](README.fa.md)

A Persian-language IVR for analog PSTN lines, built with Asterisk 20, AEL, DAHDI and an OpenVox analog card.

## Features

- Persian (`fa`) voice menu for incoming PSTN calls
- Sub-menus for 9 departments, selected by DTMF
- Direct internal dialing with validation (4 digits, range 6000–6040)
- Transfer to operator (6000) when nothing is entered at the main menu
- Invalid-input prompt in the main menu and internal dialing

## Stack

| Component | Value |
|---|---|
| OS | Rocky Linux 8 Minimal |
| PBX | Asterisk 20.22.0 |
| Dialplan | AEL |
| Telephony card | OpenVox A1610P |
| Driver | DAHDI |
| Interface | Analog PSTN |
| Audio | WAV, mono, 8000 Hz, 16-bit PCM |

## Call Flow

```mermaid
flowchart TD
    A[PSTN call] --> B[from-pstn: Answer and play welcome]
    B --> C{Input}
    C -->|0| D[Internal dialing]
    C -->|1-9| E[Department sub-menu]
    C -->|Timeout| F[Operator 6000]
    C -->|Invalid| G[invalid-option, hang up]
    D --> H{4 digits, 6000-6040?}
    H -->|Yes| I[Dial extension]
    H -->|No| G
```

## Main Menu

| Key | Destination | Extensions |
|---|---|---|
| 0 | Internal Dialing | 6000–6040 |
| 1 | Main Office | 6001–6004 |
| 2 | Procurement | 6005 |
| 3 | Management | 6006–6010 |
| 4 | Finance | 6011–6018 |
| 5 | Inspection | 6040 |
| 6 | Public Relations | 6019–6025 |
| 7 | Security | 6026–6029 |
| 8 | Administration | 6030–6034 |
| 9 | IT Support | 6035–6039 |

In a department sub-menu, the call ends if no valid key is pressed.

## Recommended Hardware

| Part | Minimum | Recommended |
|---|---|---|
| CPU | Intel Core i3, 2 cores | Intel Core i5, 4 cores |
| RAM | 4 GB | 8 GB |
| Storage | 64 GB SSD | 120 or 128 GB SSD |
| Network | 1 × Gigabit | 2 × Gigabit |
| Power supply | Standard | High-quality, stable |
| Backup power | Required for stability | Suitable UPS |
| Cooling | Working fan | Proper, continuous airflow |

## Installation

Asterisk, DAHDI and the card driver must already be installed. In the DAHDI channel configuration, incoming channels need `context=from-pstn`, and outgoing calls use group `0`.

1. Back up the current dialplan and copy the new one:

   ```bash
   cp -a /etc/asterisk/extensions.ael /etc/asterisk/extensions.ael.bak
   cp -i extensions.ael /etc/asterisk/extensions.ael
   ```

2. Put the audio files in `/var/lib/asterisk/sounds/fa/` (they are not part of the dialplan file):

   ```text
   welcome.wav            invalid-option.wav     Internal_Dialing.wav
   Main_Office.wav        Procurement.wav        Management.wav
   Finance.wav            Inspection.wav         Public_Relations.wav
   Security.wav           Administration.wav     IT_Support.wav
   ```

3. Reload and check:

   ```bash
   asterisk -rx "ael reload"
   asterisk -rx "dialplan show from-pstn"
   asterisk -rx "dahdi show channels"
   ```

## Documentation

Full technical documentation: [English](Asterisk-IVR-Technical-Documentation.pdf) | [فارسی](Asterisk-IVR-Technical-Documentation-FA.pdf)

## Future Improvements

Not implemented yet: SIP endpoints, advanced call routing, improved error handling, call monitoring, logging and centralized extension management.

## Author

**Reza Sepahvand** — Network Specialist | VoIP & Asterisk  
GitHub: [@Sphreza](https://github.com/Sphreza)
