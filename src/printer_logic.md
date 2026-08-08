Specyfikacja logiczna (wstęp) — Printer logic

Printer behaviour:
- The Compartment Printer is craftable and functions similar to other printers/stations in Astroneer.
- When a player inserts required resources into the printer interface and presses start, the printer reserves the resources, consumes 5W while printing and after printTime completes it spawns a compressed package item (or directly spawns an unpacked compartment actor near the printer).

Implementation notes:
- Build time set to 12 seconds by default for all sizes (adjustable via config file later).
- Printer requires the player to have unlocked the required tech (integration with existing tech tree optional; prototype will make it craftable at start or by a simple recipe).
- Printer UI: will show recipe, progress bar and cancel button.
