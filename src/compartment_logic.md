Specyfikacja logiczna (wstęp) — Compartment logic

Actors / Components:
- CompartmentActor (base for 1x1/2x2/3x3)
  - Properties: sizeTiles (1,2,3), internalSlots (0/1/4), socketCount (2 for 2x2 Tier-3 sockets), isMain (bool), connectedCompartmentIDs []
  - Methods: OnUnpack(), OnPack(), TryConnectTo(adjacentActor), OpenInteriorUI(player)
  - Inventory: internal inventory component exposing slots when player is inside or when opening exterior UI

- CompartmentPrinterActor
  - Methods: StartPrint(compartmentSize), CancelPrint(), OnPrintComplete()
  - Properties: currentQueue, powerDrawWhilePrinting = 5 (W), printTimeBySize {1x1:12s,2x2:12s,3x3:12s}
  - Recipe mapping:
    - 1x1: Ti x2, Fe x2, Compound x4
    - 2x2: Ti x4, Fe x4, Compound x8
    - 3x3: Ti x8, Fe x8, Compound x16

Connection rules:
- First unpacked compartment in a connected group becomes `isMain = true`.
- When a compartment unpacks adjacent (grid-snapped) to any existing compartment in the group, it auto-links: call existing.TryConnectTo(new)
- Pack/unpack retains network membership; power and logic routed via `isMain` entity.

Notes:
- Internal slots: 2x2 centered slot; 3x3 four corner slots. 1x1 has zero slots.
- 2x2 provides two interior Tier‑3 sockets for Medium Storage modules (interior mounts).
