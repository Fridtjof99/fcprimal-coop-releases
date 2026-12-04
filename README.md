# FCPCoop – releases

Unofficial online co-op mod for **Far Cry Primal** (Steam version). Play the whole game together with a friend.

This repository contains **only signed release packages – no source code**. If you got FCPCoop from anywhere else,
don't use it.

## Download and install

Download from [Releases](../../releases):

- **Windows:** `FCPCoop-Setup-<version>.exe`
- **Linux / Steam Deck:** `FCPCoop-Linux-<version>.tar.gz`

The user guide is included in the package (`USERGUIDE.html`).

## Verify the download

Every package is signed with Ed25519 (key id `839228e2f37cb057`). The in-app **Update** button refuses anything
that is not signed with this key. To check a file by hand: `FCPCoop.exe --verify-signature <file>`.

## Reporting bugs

Use **"Create bug report"** in FCPCoop, then open a [bug report](../../issues/new/choose) and attach the zip.
Security problems: please report them [privately](../../security/advisories/new), not as a public issue.

## How this was made

FCPCoop is a **Claude project**: about 95 % of the work – reverse engineering the game, writing the code, testing on
two PCs and the documentation – was done by Claude (Anthropic's AI, via Claude Code). I (Fridtjof) directed the work,
made the decisions and tested in the game.

Thanks to u/FlaZaY_29 on r/FCPrimal, whose posts first showed that Far Cry 4's co-op code is still inside Primal and
inspired this project.

## Disclaimer

FCPCoop is not made by, affiliated with, or endorsed by Ubisoft. Far Cry is a trademark of Ubisoft Entertainment.
You need your own legally owned copy of Far Cry Primal. No game files are distributed or modified.
Use at your own risk; provided "as is", without warranty.

## License

All rights reserved. Free to download and use for personal use; redistribution of modified packages is not
permitted.

---

### Norsk

Uoffisiell co-op-modd for Far Cry Primal (Steam). Last ned fra [Releases](../../releases): `FCPCoop-Setup-<versjon>.exe`
(Windows) eller `FCPCoop-Linux-<versjon>.tar.gz` (Linux / Steam Deck). Norsk brukerveiledning følger med
(`BRUKERVEILEDNING.html`), og programmet bruker norsk automatisk på norsk Windows.

Alle pakker er signert (nøkkel-id `839228e2f37cb057`); har du fått FCPCoop et annet sted fra, ikke bruk det.
Feil rapporteres med «Lag feilrapport» i FCPCoop og [skjemaet her](../../issues/new/choose).
Ikke laget av, knyttet til eller godkjent av Ubisoft. Krever eget, lovlig kjøpt eksemplar av spillet. Bruk på eget ansvar.
Alle rettigheter forbeholdt; gratis til personlig bruk.
FCPCoop er et Claude-prosjekt: rundt 95 % av arbeidet (analyse av spillet, kode, testing og dokumentasjon) er gjort av
Claude (Anthropic sin KI). Takk til u/FlaZaY_29 på r/FCPrimal for oppdagelsen og ideen.
