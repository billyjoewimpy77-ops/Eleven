# ELEVEN

An offline mesh, ledger, voice and video system that works when everything else goes down.

ELEVEN is a field system for places where the network is gone: two ledgers — money and memory, sealed the same way — a LoRa mesh that stores and forwards, sealed records you verify instead of taking on trust, offline AI, voice, and video. It is built to be owned by the people who run it. No cloud company in the middle.

## Honest status

This is R4.10, the keeper build. Bench-tested, not field-proven.

Real: sealed ledgers and hash-chained journals, fail-closed mesh encryption, a thinking brain that grounds answers in sealed records (a sealed thought is never treated as a fact), Piper voice, video transfer over WiFi, and a 24-agent town proof that runs green — Drill A re-run 87/87 on this build.

Not real yet: no real radio test, no live phone call, no run on a real board. The next milestone is a two-node real-radio store-and-forward field test.

## What's here

- `ELEVEN_FIELD_V7_5_MODULAR_R4_10.py` — the whole system in one file, 50 modules, 955,303 bytes. MD5 `bae0a699269e75f96a4271717c3e1868`.
- The bundle extracts into its modules; the test battery runs from the extracted tree (mesh fail-closed, pinned verify, roster, seam, telephony, video, and the big-town proof).

## The rules it runs on

- A payment is a sealed memory and a memory is a sealed entry: same seals, same chains, same fail-closed checks.
- A thought is not a fact. Sealed thoughts never ground a later answer.
- Revocation stops future transactions only, and it is time-scoped: a record sealed before revocation still verifies.
- If encryption fails, the write fails. Nothing is ever sent in cleartext and reported as sent.

## License

GNU Affero General Public License v3.0 — see LICENSE.

Copyright (C) 2026 ADGINUS LLC. ELEVEN is free software: you can redistribute it and/or modify it under the terms of the GNU Affero General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

## Credit

Built by ADGINUS LLC. ELEVEN is for everyone.
