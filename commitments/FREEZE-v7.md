# Protocol freeze - v7 (wide-sources cohort), 8 Dec 2026

Protocol v7 of the FOMC forecast pilot is frozen as of the commit that adds this file. Rule S1 (`protocol/design.md`, section B): no scored v7 forecast before this freeze is committed and witnessed.

- **Builds on:** v6 (`protocol/FREEZE.md`, combined fingerprint `4b0fe75b8e7f257238cb3bfb2bff91ecbca401a7b0aba3909a63a651febc51ab`), unchanged.
- **Changes:** the four files below only (see `v7.md`).
- **Scope:** checkpoint J2 (FOMC-2027-01, 10 Dec 2026), in parallel with v6 J2. Later checkpoints join only by a ruling recorded in `v7.md` before their T0.
- **Frozen by:** the lab's principal, Michael Levinson, through his chat session of 8 Dec 2026, before the December decision.
- **Forecasts existing under v7 at the freeze:** none. The source rule was tried once in an unscored capture test (7 Dec); no model saw its output.
- **Witness:** this file is also committed to the public repository mhlevinson/FOMC-forecast-commitments and archived there.

## Fingerprints (sha256)

Check from the repository root with `sha256sum -c` on the lines below.

```
b70d55d1cea587cdcbe5a38fbf600c531b83288f95f7ce52d76eebefd5c9b667  protocol-v7/build_supplemented_pack.py
4666487ca7c8ccba2f3f5c21459c49d963471a381301bfa154e2fa56163afe40  protocol-v7/run_sheet_J2v7.md
ee221d0ab3cdcf22889615334525e04696f43645d1b492fc9803d471f6b035fb  protocol-v7/sources_supplement.md
89fd4863aeb4bc0f98e89b7c25a565cc37aa607a81ae1dec14a4bdfa92a2f030  protocol-v7/v7.md
```

**Combined fingerprint** (sha256 of the four lines above as a text file, one line per file, ending in a newline): `662a228aeae2e01f7ed3a594e9a297fe2510e76850723c719e7b9be8b2a685f9`
