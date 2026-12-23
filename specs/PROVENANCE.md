# Provenance of the Discovery snapshots

Every file's source, revision, review date and digests are in **Current pins** below, kept by
`scripts/api_review.py` with `sources.json`. `scripts/inventory.py` also writes the revisions and digests
to `analysis/provenance.csv`.

```
python3 scripts/api_review.py check                     # what has changed since we pinned
python3 scripts/api_review.py update --reviewed CODE    # check prints this line
```

Re-pinning is one change with everything derived from it: run `inventory.py`, `scope_allowlist.py` and
`check_doc_claims.py`, and correct the prose.

Google publishes **Discovery documents**, not OpenAPI. They are the artifact Google's own client
libraries are generated from, so they are authoritative rather than best-effort — but they are
snapshots of a moving target. **Re-fetch and diff before trusting them.**

Each method's `scopes` array is the only source used for scope claims in this repository.
Google's prose documentation is known to disagree with it: `csa-google-gmail-calendar` found the
Calendar docs listing three read-only scopes on the page describing event creation, and the Gmail
docs omitting `gmail.modify` while describing trash.

## Why there are two digests

**The raw sha256 is not a drift signal.** Google's Discovery service serializes JSON object keys
in a non-deterministic order, so two fetches of an identical document produce different bytes and
a different sha256. On the 2026-09-16 re-fetch, **all 26 files came back with a different raw
sha256 — but three of them were semantically identical to the stored copy**: `calendar-v3`,
`cloudsearch-v1` and `groupssettings-v1`, each with the same revision, the same byte count, and
only the key order reshuffled. Comparing raw digests alone would have reported drift in 26 of 26
files where the true answer was 23.

The **canonical sha256** is the digest of the document re-serialized with sorted keys and no
insignificant whitespace. It is stable across fetches and is the digest to compare when answering
"has this changed":

```bash
python3 -c "import json,hashlib,sys;print(hashlib.sha256(json.dumps(json.load(open(sys.argv[1])),sort_keys=True,separators=(',',':')).encode()).hexdigest())" specs/gmail-v1.json
```

The raw sha256 stays recorded because it identifies the exact bytes committed here.

## Change log

- **2026-12-22** (2026-12-23 UTC, as in the table below) — Re-pinned all 26 after review. 718 to 720 methods: Chrome Management +10, Workspace
  Events −8. 34 Gmail and Calendar methods accept different scopes, nearly all of them added narrower ones. No method changed class.
  `READ_SAFE` 260 to 264, `READ_NO_SCOPE` 12 to 9, `MUTATING` 394 to 395, scope catalogue 175 to 192.
  The allowlist is unchanged at 34. Details in `analysis/API-SURFACE.md` §12.
- **2026-09-16** — Re-fetched all 26. **23 revisions moved**; 3 were unchanged. **9 methods were
  added, 0 removed, and no existing method's `scopes` array changed** — the read/write
  classification of every previously-classified method is intact. The new methods are 3
  Chrome Management SaaS-usage reports (all `chrome.management.reports.readonly`) and 6
  `meet.spaces.members.*` (2 reads under `meetings.space.readonly`, 4 mutating). Totals moved
  709 → 718 methods, 255 → 260 `READ_SAFE`, 390 → 394 `MUTATING`; `READ_NEEDS_RW` (52),
  `READ_NO_SCOPE` (12), the scope catalogue (175) and the **phase-1 allowlist (34 scopes) were
  all unchanged**. Added the canonical digest, and the per-file source URL and byte count this
  file had previously delegated to `analysis/provenance.csv`.
- **2026-09-01** — Initial fetch of all 26 documents.

## Current pins

<!-- api-review: generated, do not edit -->
| File | Version | Operations | Schemas | Reviewed (UTC) | Source |
|---|---|---:|---:|---|---|
| `admin-datatransfer_v1.json` | 20261215 | 5 | 6 | 2026-12-23 | https://admin.googleapis.com/$discovery/rest?version=datatransfer_v1 |
| `admin-directory_v1.json` | 20261215 | 128 | 111 | 2026-12-23 | https://admin.googleapis.com/$discovery/rest?version=directory_v1 |
| `admin-reports_v1.json` | 20261215 | 6 | 27 | 2026-12-23 | https://admin.googleapis.com/$discovery/rest?version=reports_v1 |
| `alertcenter-v1beta1.json` | 20261214 | 11 | 80 | 2026-12-23 | https://alertcenter.googleapis.com/$discovery/rest?version=v1beta1 |
| `calendar-v3.json` | 20261216 | 38 | 39 | 2026-12-23 | https://calendar-json.googleapis.com/$discovery/rest?version=v3 |
| `chromemanagement-v1.json` | 20261217 | 71 | 200 | 2026-12-23 | https://chromemanagement.googleapis.com/$discovery/rest?version=v1 |
| `chromepolicy-v1.json` | 20261217 | 14 | 52 | 2026-12-23 | https://chromepolicy.googleapis.com/$discovery/rest?version=v1 |
| `cloudidentity-v1.json` | 20261216 | 70 | 121 | 2026-12-23 | https://cloudidentity.googleapis.com/$discovery/rest?version=v1 |
| `cloudsearch-v1.json` | 20261211 | 49 | 223 | 2026-12-23 | https://cloudsearch.googleapis.com/$discovery/rest?version=v1 |
| `docs-v1.json` | 20261217 | 3 | 202 | 2026-12-23 | https://docs.googleapis.com/$discovery/rest?version=v1 |
| `drive-v3.json` | 20261215 | 64 | 54 | 2026-12-23 | https://www.googleapis.com/discovery/v1/apis/drive/v3/rest |
| `driveactivity-v2.json` | 20261215 | 1 | 66 | 2026-12-23 | https://driveactivity.googleapis.com/$discovery/rest?version=v2 |
| `forms-v1.json` | 20261216 | 10 | 64 | 2026-12-23 | https://forms.googleapis.com/$discovery/rest?version=v1 |
| `gmail-v1.json` | 20261214 | 79 | 56 | 2026-12-23 | https://gmail.googleapis.com/$discovery/rest?version=v1 |
| `gmailpostmastertools-v2.json` | 20261221 | 14 | 33 | 2026-12-23 | https://gmailpostmastertools.googleapis.com/$discovery/rest?version=v2 |
| `groupssettings-v1.json` | 20220614 | 3 | 1 | 2026-12-23 | https://groupssettings.googleapis.com/$discovery/rest?version=v1 |
| `keep-v1.json` | 20261216 | 7 | 16 | 2026-12-23 | https://keep.googleapis.com/$discovery/rest?version=v1 |
| `licensing-v1.json` | 20261218 | 7 | 4 | 2026-12-23 | https://licensing.googleapis.com/$discovery/rest?version=v1 |
| `meet-v2.json` | 20261217 | 24 | 36 | 2026-12-23 | https://meet.googleapis.com/$discovery/rest?version=v2 |
| `people-v1.json` | 20261220 | 24 | 72 | 2026-12-23 | https://people.googleapis.com/$discovery/rest?version=v1 |
| `script-v1.json` | 20261214 | 16 | 31 | 2026-12-23 | https://script.googleapis.com/$discovery/rest?version=v1 |
| `sheets-v4.json` | 20261216 | 17 | 276 | 2026-12-23 | https://sheets.googleapis.com/$discovery/rest?version=v4 |
| `slides-v1.json` | 20261217 | 5 | 155 | 2026-12-23 | https://slides.googleapis.com/$discovery/rest?version=v1 |
| `tasks-v1.json` | 20261220 | 14 | 9 | 2026-12-23 | https://tasks.googleapis.com/$discovery/rest?version=v1 |
| `vault-v1.json` | 20261215 | 33 | 73 | 2026-12-23 | https://vault.googleapis.com/$discovery/rest?version=v1 |
| `workspaceevents-v1.json` | 20261221 | 7 | 8 | 2026-12-23 | https://workspaceevents.googleapis.com/$discovery/rest?version=v1 |

SHA-256 of the exact bytes here:

```
645f71085b410a2c01d39c42d66b088d8b7d5958850397dc803f5599fcdf1059  admin-datatransfer_v1.json
46007d2ee9af7a3a0a463e359b3bb47e7014453749bdf9588f600d6c2bc341ee  admin-directory_v1.json
a950db8d1cff66e7a0875942d01f52aec57f20f22ae48b6f37d23ee01d32f7e1  admin-reports_v1.json
f9f1c21d55b1dbfcfdb42678800153bd07ef9bdba480925b626506064d33fcf2  alertcenter-v1beta1.json
0745d2c1c30c220ebb4a04e8cdcbce615b52aa71048f10792528ed96ded6d78e  calendar-v3.json
6206daf0fafe4fdd0acd422fa7a61a41786144394ee80e417a84513c9bd311fb  chromemanagement-v1.json
b9a80d7d36a057e1b23a7b86de26dbd054551108ce3c033e85f02a5b6efd1a6d  chromepolicy-v1.json
1e5fa4b2dbfb8175bb410702dbbbb280387b4a55b29c6cc403ef0cd43e675a17  cloudidentity-v1.json
e040474282030b05a0d5f1febd1feb72f6b5899fc8bd8cb52ef84270b6b840e8  cloudsearch-v1.json
b3243df089e3d0ccead900f9435d1832e007318ec059dd247bdc14661d41ed70  docs-v1.json
3c1fd03aaeabb88a2a4bca16a392166131febfd85393a0ec92de4544ca43950f  drive-v3.json
894296a0d9277ee1ecd54da3a00b8dda4f43f24481df0ce6996b33b503f8e2f0  driveactivity-v2.json
68e285baad08193a7582cc979dfd643f2422d2e4d95124bafffa02e2db4617d0  forms-v1.json
15cb8f25660b7ca21425d336adf45323527ccc6943488986307817ffa9adc855  gmail-v1.json
ab3ac3b79fd6a3d09516859eb768414606e8e7b05f9cf2de1437233ac16602a1  gmailpostmastertools-v2.json
9ef2d75cf6bb83f068370c1cfeb8d72b4bf0eeea4f45aef4298d5215afddb2c8  groupssettings-v1.json
ffb4aa42a7b66df66cf78c43b923b054f336ee9b87198cdcba75fcb41a9f1e11  keep-v1.json
4446c8ff1aac4ac112aaf1847573373cd27e2c8875fcd1fcfe2d3d23c4d7f3b5  licensing-v1.json
917149540b7ce45438e6ce88fce8669d9366d152f166e0199920f82908ed7b15  meet-v2.json
e4c0927bbddb78c6fdbfb924ed6f14909d8fdf90163b3419dafa022665c7fc2d  people-v1.json
168fbcdea958e9226a86bdebac1885fea59495f07949f288502f053a4ce70bb8  script-v1.json
3c4714ea38e89cdfc42ee8beffc81eb88e0b9d5ff17cb2948d91c6da1562b448  sheets-v4.json
a97bfcf55ca79d266761529be249e924a7d0ddf3800e9252a1c4c9deabb757cf  slides-v1.json
38b76b2e5d85d75c532a41d37cf1f530a49ca672ffe590a73f89c52f870a02eb  tasks-v1.json
7a7a723793a141d78eec5c4f8dbf0d8581a013fdc3cc5f1b743e622522258e74  vault-v1.json
75fe3adf0704197b9fa302ff1a7a1802d349c1fdc3d5a06efcf4ae7478548743  workspaceevents-v1.json
```

SHA-256 ignoring key order, which is the one that shows a real change:

```
ba64ba59410f51f85afb351892f50cc7898764c39e818b2af6b0f3c8129b34ac  admin-datatransfer_v1.json
4c6e9fd5d2b8faee13ec80b564013e2819306e4823c45d7a3a57ef05342f832b  admin-directory_v1.json
14dfa1ed36a4173188c9ee2d40cbde0960b39fa68de37dbb36e09d64e8b28ae7  admin-reports_v1.json
a70a5b98095ce6d7ff2fa274e7e2b067f5851e5038f3beafd7250788b3c5dc49  alertcenter-v1beta1.json
b7f2b8bef8f83f29ba75318a275ebe6765ee96cf004da0bdd7813b7a6955d5dc  calendar-v3.json
dff94ca5f5bf0823fa38b31ccf917b1e6f4e493759135272b693112ad955b49b  chromemanagement-v1.json
68d431f95aa3b5dc41fa93f5cde4113d7f71d1eec21d4d0351271ae33c73fff0  chromepolicy-v1.json
d3cdd6eb5870ccbd0d0f40504bb5002606779f904065eec34d9b0ecce61e6904  cloudidentity-v1.json
5f3cf85114f3a2514ef603abb5ac65cd9819be196796aa22d55b012c2e11f333  cloudsearch-v1.json
23fc41eb8682e8697a6551190d4e93bbb85aa413bbf35377be26ce9ff41a94a9  docs-v1.json
df68dccac3961a46b9a114921b17ac6b8f95f3d4717f2f5003a80c4b98442333  drive-v3.json
2aac4422f72b6e5143fe8b7f2b319ba9e13b99f42c4895708a73ea4b25c7cc7e  driveactivity-v2.json
825856d0a34295c65c6d27f0f5f312ffe33309b3d166c92cd8a7e0d1636a9258  forms-v1.json
d5a4ebf5028b3730d0f81754bda5cbc858c53df65889c1f33ee868144938f008  gmail-v1.json
2187580f9520285d081133d8e53dc7d5a408dfc921d1c73f1e5125ec5c924c2b  gmailpostmastertools-v2.json
c40c5ba51914961ec6505c557c71bae275b363dd385fd1dcd9c9d03f5b54ba6f  groupssettings-v1.json
6b62615c708fed42f7b17ddfb82dfa60bec2639ab462ccde8c64c5f3675625b1  keep-v1.json
dbc738a53f26c356fb63053a903d795c87b55a1dbd348f26483579564aa3bfa4  licensing-v1.json
d55d56537ce26c25f8cce68ca4ac17dc9bf640ca5e874a05022f02bee9c3e06d  meet-v2.json
da4d0828f3a920217b384ebefcd08b267d200d7d08f59aab047972fd4a825e74  people-v1.json
85540497a44287068d92234c10cb15843449d1bd3ce15742745bfa510db3b1fe  script-v1.json
8ba457f7a7881d99b2175bc661e69e7e73efffa748f3fbf28cff84f5d02fafbf  sheets-v4.json
e97ab6bfa1a40724e6747907645a43350ee6ed8e0e00926c9182cfafc3627c65  slides-v1.json
f30a70ce5cb020d9732a5b117abb23becc9a061e42076fcecf4e9d6cf29fb6fa  tasks-v1.json
7fee1d4487cd85da12a49e68d60495a91ccdff9729f2951d7081c516bb3f9194  vault-v1.json
959536af6099cdbdb15155b9dd3fd62ade62b20c8e44c5a4e2d8d3b8a90680f5  workspaceevents-v1.json
```
<!-- /api-review -->
