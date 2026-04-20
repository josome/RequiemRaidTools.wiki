## Kompletter Loot-Flow (Prio → Roll → Assign):
```C
/reqrt start            ← aktive Session anlegen (falls keine da)
/reqrt testprio         ← Item aus Inventar + Fake-Kandidaten setzen
/reqrt testroll         ← Roll-Ergebnisse + FinalizeRoll → Assign-Button erscheint
→ Assign-Button klicken
→ close active session
```

## PendingLoot-Tab manuell (echtes <-Klick-Verhalten):
```C
/reqrt start
/reqrt test             ← Item in pendingLoot einfügen
→ < Button im LootTab   ← aktiviert Item (setzt currentItem)
/reqrt testprio         ← optional: Fake-Kandidaten nachladen
/reqrt testroll         ← optional: Roll auswerten
→ Assign-Button klicken
→ close active session
```
## Multi-Drop:
```C
/reqrt start
/reqrt testmulti 2      ← 2 Kopien + currentItem + FinalizeRoll
→ "Assign All (2)" klicken
→ close active session
```
⚠️ testmulti hat einen Bug: schreibt auf currentRaid.pendingLoot statt session.pendingLoot (Zeile 324 in Test.lua). Wenn eine Session aktiv ist, landet das Item an der falschen Stelle — die Remove-Logik in AssignLootConfirm findet es nicht.

## Log-Tab / historische Daten:
```C
/reqrt testsetup        ← fertige Closed-Session mit 2 Raids einfügen
/reqrt testunassigned   ← Unassigned-Raid-Snapshot einfügen
```

## Delete all Testsessions