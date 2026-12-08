# Hardware Inventory

- **Last updated:** 7 December 2026
- **Status key:** Owned · Ordered · Received · Considered · Rejected

Nothing here is bought unless it says **Owned** or **Received**. Prices are old estimates and must be checked again before buying.

## Owned

| Item | Details | Status | Notes |
|---|---|---|---|
| Laptop | Lenovo ThinkPad T14s Gen 3 AMD | Owned | Admin machine and virtual lab host. **RAM amount and free disk space to confirm.** |
| Laptop OS | CachyOS (Arch-based), KDE Plasma, Wayland, UFW | Owned | Use `pacman` commands here |
| Phone | iPhone 16 | Owned | Useful for alert notifications and Jellyfin testing |

## Ordered / awaiting arrival

| Item | Details | Status | Condition | Notes |
|---|---|---|---|---|
| Hard drives | 4 × 4TB (16TB raw) | Ordered | Unknown | Model, new or used, and SMART health to record on arrival |
| NAS | Model unknown | Ordered | Unknown | Record model, bays, CPU, RAM and whether it still gets security updates |

### Arrival checklist (fill in when they arrive)

| Check | Drive 1 | Drive 2 | Drive 3 | Drive 4 |
|---|---|---|---|---|
| Model | | | | |
| Serial (keep private, do not publish) | | | | |
| CMR or SMR | | | | |
| Power-on hours | | | | |
| Reallocated / pending sectors | | | | |
| SMART short test | | | | |
| SMART long test | | | | |

| NAS check | Result |
|---|---|
| Make and model | |
| CPU / RAM | |
| Number of bays | |
| Still receives OS security updates? | |
| Physical condition | |

## Considered (not bought)

Historical estimates from earlier research. **Not verified: listings may be wrong or gone.**

| Option | Est. price | Likely specs (unverified) | Strengths | Weaknesses |
|---|---|---|---|---|
| QNAP TS-669 Pro | ~€190 | 6 bays, older Atom, 1GB RAM | Many bays | Old, weak CPU, poor transcoding, likely out of OS support |
| Dell OptiPlex 3070 Tower | ~€127 | i5-9500, 8GB RAM, 1TB HDD, UHD 630 | Quick Sync, room for RAM/NVMe | Need to check how many 3.5" bays, SATA ports and power connectors |
| Dell OptiPlex 3080 Micro | ~€136 | i3-10105T, 8GB RAM, 256GB NVMe, UHD 630 | Very low power, Quick Sync | Almost no internal storage expansion |
| Dell Precision T3600 | ~€132 | Xeon E5-1607, 8GB RAM, 256GB SSD, GTX 650 | Plenty of space | Old, higher idle power, no Quick Sync |
| QNAP TS-453D / TS-653D | Not priced | — | Modern NAS | Price to check |
| Synology DS920+ | Not priced | — | Polished software | Price to check, limited to Synology ecosystem |
| ASUSTOR AS5304T | Not priced | — | Modern NAS | Price to check |

**Decision status:** Blocked until the NAS model is known. Working assumption *(not a recommendation yet)*: if the NAS that arrives is modern and supported, pair it with a small Quick Sync PC for compute. If it is old or unsupported, an all-in-one tower holding all four drives may be better. A proper comparison with current prices, idle power and Irish electricity costs comes once the NAS is known.

## Rejected

None yet.
