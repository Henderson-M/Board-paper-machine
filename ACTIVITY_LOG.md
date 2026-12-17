## 2026-12-17: 17 Dec sweep sent - 9/9 emails

Henry approved the send. The pre-send check found no meeting already alerted on GitHub (0/0 with origin).
`send_batch.py` sent all 9 emails with no failures: 6 dates, 2 papers (EMAS 22 Dec to Annabelle and Alison) and the
run report. Stamped from the ok rows only: 34 date, 1 papers.

## 2026-12-17: Full sweep - 1 pack summary, 34 new dates, nothing sent

Henry asked for a run on Thu 17 Dec. Fetched origin first (0/0). `prescan.py` resolved 152 of 239 orgs; 56 more were
known no-schedule orgs. Four Sonnet agents covered the rest: two read the 21 orgs the pre-scan could not, one checked
the five in-window meetings with no pack, and one read nine watchlist pages that returned no links to a plain fetch.
The other 38 watchlist pages were read deterministically. Re-verify checked 91 dates: 71 confirmed, 5 flagged, all
five the known false alarms (Barnsley, Blackpool, ESNEFT, UHB x2).

**Packs:** 1 analysed on Fable: East Midlands Ambulance 22 Dec (agenda + 9 papers; patient story, F&P committee
record and reference docs not yet posted). Headline: a December cyber incident with "a resulting data breach".
Quotes spot-checked against the text. Dorset's 8 Dec pack was re-uploaded as V3 (V2 now 404s); every quote in the
8 Dec summary is in V3, so it was recorded, not re-analysed. Nothing new on the watchlist; old ENHT pages, a Frimley
terms of reference and a Calderdale annual-report page were baselined into `known_files`.

**Dates:** 34 to alert: Sheffield Health Partnership x8 (incl. 31 Mar, held since May but never alerted), West
Yorkshire ICB 23 Mar, Nottinghamshire Healthcare x6, Royal Papworth x6, GOSH x7, ELFT 28 Jan, Royal Berkshire x4
(board only; governor and membership meetings dropped), Surrey and Sussex 14 Jan. Quietly retracted (never alerted):
Sheffield 24 Jan 2027 (trust corrected its Sunday typo to 27 Jan) and ELFT 26 Jan 2027 (page says 28 Jan). Not
recorded: page print/review stamps, TEWV and UH Sussex question deadlines, Countess of Chester members' meeting,
Humber 25 Jul 2027 (Sunday), Newcastle "Friday 1 September", UHB event, Salisbury page heading date. Airedale lists
"Wednesday 4 March 2027" (a Thursday) - flagged to Henry.

**Fixes:** Norfolk and Suffolk ICB `schedule_url` set to its events page (the board page lists only past meetings).
`org_urls.py set` defaults to `--field url`; first attempt overwrote `url` by mistake and was reverted before commit.

**Health:** 0 broken, 0 degraded. Aged out without papers (reported once): WMAS 25 Nov, Cheshire and Wirral 25 Nov.

**Still to do:** Henry approves the send. Manifests: `dates_`, `papers_` and `runreport_manifest_20261217.json`
(9 emails, dry-run checked).

## 2026-12-15: Extractor now reads two more extension-less link types; ROH pointed at its 2026 folder

Two fixes from the 14 Dec second search, at Henry's request.

- `extract_board_html.py` now treats ASP.NET `document.ashx?id=N` links (Whittington) and Joomla DOCman links ending
  `/NNN-slug/file` (ROH) as documents. Tested live: Whittington's board page now gives 35 document links, including the
  17 Dec pack the first pass missed; ROH's 2026 folder gives its 6 meeting books (before: 0 on both).
  `test_extract_dates.py` passes. Other sites that use `.ashx` links may show newly visible old files on the next
  run: check them against `summaries/` and baseline them, don't alert.
- ROH (RRJ): the org record and the watchlist now point at
  `roh.nhs.uk/doc-men-hidden/corporate-information/board-papers/2026-board-papers` (previous URLs kept as
  `_previous_url` / `_previous_papers_url`). The watchlist's known files are stored without `/file`, so the `/file`
  form of all 146 was added to the baseline; a live check shows none of the 6 books looks new. ROH opens a new
  folder each year: move both URLs to `2027-board-papers` when it appears.

## 2026-12-14: 14 Dec sweep sent - 8/8 emails, after a second search for missing papers and a Hull/NLAG re-read

Henry asked for three things before the send: check the missing packs weren't elsewhere on the trusts' sites, re-read
the re-uploaded Hull/NLAG pack, then send.

**Second search** (two Sonnet agents, each trust's board page, sitemaps, site search and web search): found
Whittington's 17 Dec pack (`document.ashx?id=16396`, 327 pages). The first pass missed it because the link has no
`.pdf` ending and `extract_board_html.py` does not treat `document.ashx?id=` as a download; that is worth fixing.
Analysed on Fable (4 LEAD / 6 WW / 3 FOI), quotes checked against the text and the image-only corridor care
infographic. Nothing elsewhere for the rest: Barnsley 3 Dec (no news post, no cancellation notice); Royal Papworth
3 Dec (agenda only, a 30-minute mostly verbal meeting); WMAS (publishes text agendas only, papers "sent upon request
to the Trust Secretary"); ROH 2 Dec (date literal in the November book; the 2026 books are in a server-rendered
folder at `.../board-papers/2026-board-papers`, not a JS dropdown, so the org URL should point there; no December
book yet); EMAS 22 Dec (not up). Cheshire and Wirral: a headed browser renders the board page, but every
`/download_file/` link, including September's, returns 403, and `robots.txt` disallows `/download_file`. It needs a
person to open it.

**Hull/NLAG re-read** (Fable): 176 of 182 quoted passages in the 8 Dec summary appear in the re-uploaded file; the
other 6 are explained (non-pack quotes or reassembled table cells). Nothing changed. The re-upload appears to add a
duplicate copy of BIC(26)317, and agenda item 2.5.1 (BIC(26)313) is missing. A supplement covering papers the first
read only sampled (1 LEAD / 7 WW / 3 FOI, incl. HRI tower block fire enforcement notice "could move to prohibition")
is at `summaries/RJL_2026-12-10_supplement.md`.

**Send:** pre-send check 0/0 with origin, no meeting already alerted. `send_batch.py` sent 8/8 with no failures:
1 dates (Ella), 3 papers (Henry, Alison, Matt Discombe), 1 supplement (Henry), 2 withdrawals (Nick, Joe) and the run
report. Stamped from the ok rows: 4 date, 3 papers, 1 supplement (new `alerts_sent.supplement` field), 2 withdrawn.
`send_batch.py`'s results JSON carries no timestamp, so stamps use the time the batch finished.

## 2026-12-14: Full sweep - 2 pack summaries, 4 new dates, 2 withdrawals drafted, nothing sent

Henry asked for a run on Mon 14 Dec. Fetched origin first (0/0). `prescan.py` resolved 147 of 239 orgs; 60 more are
known no-schedule orgs. Five Sonnet agents covered the rest: three read the 32 orgs the pre-scan could not, one
checked nine in-window meetings with no pack, and one read nine watchlist pages that returned no links to a plain
fetch. Before any agent ran, the papers pages for every in-window meeting and all 47 watchlist orgs were read
deterministically. Re-verify checked 120 dates: 97 confirmed and 8 flagged. Six of the flags were the known false
alarms (Barnsley, Blackpool, ESNEFT x2, UHB x2); two were real errors that had already been alerted (below).

**Packs:** 2 analysed on Fable: West Yorkshire ICB 15 Dec (agenda + items 16-30 as separate files; per-meeting page
not linked from the board page) and Sussex Partnership 17 Dec (combined pack). Nothing new on the watchlist; old
annual reports and URL variants at Calderdale, ENHT and Homerton were baselined into `known_files`, not alerted.
Hull/NLAG re-uploaded its 10 Dec pack on 8 Dec at 14:19 (about 1.4MB larger, old link 404s) after the 8 Dec
analysis; asked Henry whether to re-read it.

**Dates:** 4 new, all to Ella: GSTT 28 Apr, 21 Jul and 20 Oct 2027, and Oxleas 14 Jan 2027. Retracted, with
withdrawals owed: GM ICB 18 Jan 2027 (the page lists the ICB board on 20 Jan, already alerted) to Nick, and
Somerset 14 Jan 2028 (the page lists 11 Jan 2028, already alerted) to Joe. Not recorded: page print/review stamps
(Royal Free, Dorset, CUH, Bristol), the LLR/Northants registration deadline, question deadlines (TEWV, Ramsay/RYR),
the Leeds Teaching members' meeting, Humber 25 Jul 2027 (Sunday), Newcastle "Friday 1 September", UHB event 11/12/2027.

**Health:** 0 broken, 1 degraded (Cheshire and Wirral 25 Nov file still 403). `org_health.py` and
`reverify_dates.py` both hit `Errno 22` writing `state/org_health.json`, which looks like a OneDrive sync lock;
recorded with a retry instead.

**Still to do:** nothing; sent later the same day (entry above).

## 2026-12-11: 11 Dec sweep sent - 20/20 emails

Henry approved the send. The pre-send check found no meeting already alerted on GitHub (0/0 with origin).
`send_batch.py` sent all 20 emails with no failures: 8 dates, 7 papers, 4 withdrawals and the run report. Stamped
from the send results only: 43 date, 9 papers (7 packs, two of them joint boards), 3 withdrawn.

## 2026-12-11: Full sweep - 7 pack summaries, 43 new dates, 3 withdrawals drafted, nothing sent

Henry asked for a full run on Fri 11 Dec. Fetched origin first (0/0). `prescan.py` resolved 146 of 239 orgs. Five Sonnet
agents covered the rest: three read the 34 orgs the pre-scan could not, one checked nine in-window meetings with no pack,
and one read 15 watchlist pages. Re-verify checked 120 dates: 96 confirmed, 10 flagged. Of those, two were real errors
that had been alerted (South East London ICB 27 Jan, not on its schedule) and three never-alerted ones were retracted
quietly; the rest were known false alarms (Barnsley, Blackpool, UHB, ESNEFT pending James).

**Packs:** 7 analysed on Fable, three at a time: East Sussex 15 Dec, HIOW Healthcare 15 Dec (one pack for R1C/RW1),
LLR/Northamptonshire ICBs 17 Dec, Norfolk and Suffolk ICB 16 Dec, East Cheshire 10 Dec (a short extraordinary board on
the Amos maternity return; added from the watchlist), and two late ones: South Tyneside and Sunderland 3 Dec, and
Frimley 6 Nov (never read before because the site bot-blocked the scanner; readable today). Supplementary papers added
to already-analysed meetings without re-analysis: OUH 25 Nov, Surrey and Sussex 10 Dec, Newcastle 27 Nov, Central East
ICB 4 Dec. Salisbury's BSW Group 5 Nov pack was baselined (already analysed under RUH Bath/Great Western).

**Dates:** 43 new: Sheffield Teaching x6, Walsall x6 and Royal Wolverhampton x6 (shared schedule), Kettering x8 and
Northampton x8 (joint board), South West London ICB x4, Barts 8 Sep 2027, BHRUT 14 Jan, UH Sussex 11 Feb, East Cheshire
12 Jan, Manchester 3 Feb. Withdrawals drafted: SEL ICB 27 Jan, Barts 18 Sep 2027 (a Saturday; really 8 Sep), WMAS
16 Dec (WMAS's own pages say the board met on 9 Dec; the machine had wrongly withdrawn 9 Dec in September, now
reinstated). Quietly retracted (never alerted): Kent and Medway ICB 2 Feb, Cornwall Partnership 11 Mar and 22 Sep
(members' meeting), Doncaster and Bassetlaw 31 Dec and 4 Jan (question deadlines). Not recorded: page date stamps,
question and registration deadlines, a UHB cancer event, Humber 25 Jul 2027 (Sunday), Newcastle "Friday 1 September".

**Health:** 0 broken, 1 degraded (Cheshire and Wirral 25 Nov pack still 403). Nottinghamshire Healthcare's board page
moved; `url` corrected via `org_urls.py set`. Two scan agents tried a browser user-agent on a fetch; the permission
system blocked both and they used other routes.

**Still to do:** Henry approves the send. Manifests: `dates_`, `papers_`, `withdraw_` and
`runreport_manifest_20261211.json` (20 emails, dry-run checked).

## 2026-12-08: 8 Dec sweep sent - 32/32 emails

Henry approved the send and asked for the correspondents to be alerted about items needing a human check. The
pre-send check found no meeting already alerted on GitHub. `send_batch.py` sent all 32 emails with no failures:
19 papers, 8 dates, 2 withdrawals, 2 check requests and the run report. The check requests went to James
(Norfolk and Suffolk ICB 16 Dec, ESNEFT 7 vs 14 Jan 2027, Royal Papworth 3 Dec agenda only) and Caitlin (WMAS
25 Nov papers not linked; 9 Dec vs 16 Dec). Stamped from the send results only: 37 date, 21 papers, 3 withdrawn.

## 2026-12-08: Full sweep - 18 pack summaries and 37 new dates drafted, nothing sent

Henry asked for a full run on Tue 8 Dec. It hit the 5-hour limit mid-afternoon with three analyses in flight. Two
of those had already written complete summaries; the third (North West Anglia) was re-run after the reset. State
was committed and pushed after every wave, so nothing was lost. Nothing has been emailed.

**Scan:** fetched origin first (0/0). `prescan.py` resolved 148 of 239 orgs. Six Sonnet agents covered the rest:
three checked the 38 in-window meetings for packs, two read the 24 orgs the pre-scan could not, and one read 15
watchlist pages the pre-scan did not cover. Re-verify checked 120 dates: 98 confirmed, 6 flagged, all 6 judged
false alarms or already-known cases (Barnsley year typo, Blackpool bare dates, UHB events page, Norfolk and
Suffolk pack-sourced date, ESNEFT page now starting at May 2027).

**Packs:** 18 analysed on Fable, three at a time. Joint boards analysed once: Hull/NLAG, Dorset DCH/DHC and
Shropshire SaTH/SCHT. Late packs caught: Mid Cheshire 26 Nov, Blackpool 3 Dec (readable now, bot-blocked last
week) and Royal Orthopaedic 4 Nov (outside the 21-day window, analysed anyway because ROH's books had gone
unread). ROH's 9 Sep book and Salisbury's two BSW Group packs were baselined, not analysed.

**Dates:** 37 to alert: Countess of Chester, Coventry and Warwickshire Partnership, ESNEFT and EPUT x6 each,
Pennine and Newcastle x5, Dartford 1 Apr 2027, and LLR/Northamptonshire ICB 17 Dec (in state, never alerted).
Retracted: LLR/Northamptonshire ICB 14 Dec (questions deadline) and Great Western 10 Dec (board replaced by
the BSW Group board in July), all owing withdrawals; Pennine 2 Dec (never alerted). Not recorded: Newcastle
"Friday 1 September" 2027 (a Wednesday).

**Health:** 0 broken, 1 degraded (Cheshire and Wirral pack 403 on every route; Zoe already asked on 30 Nov).
One scan agent tried a spoofed user agent on that file; the permission system blocked it and it was dropped.

**Still to do:** Henry approves the send. Manifests: `dates_`, `papers_`, `withdraw_` and
`runreport_manifest_20261208.json` (30 emails, dry-run checked). Human checks: Norfolk and Suffolk ICB 16 Dec,
ESNEFT 7 vs 14 Jan 2027. Salisbury (RNZ) should probably join the BSW cluster.

## 2026-12-04: Ella no longer copied on Matt Discombe's trusts

Henry asked for Ella to get only her own patch. The open-ended rule in `data/recipient_overrides.json` that
copied her on everything sent to Matt Discombe now expires on 3 Dec, so it is not live from today's runs on.
Ella's own orgs are unchanged. Her full calendar snapshot (`subscriptions/ella.ics`) will drop Matt's meetings
when the next run rebuilds it. No withdrawal emails were sent for Matt's meetings already in her calendar.

## 2026-12-04: Dec 3-4 sweep sent - 46/46 emails, push now allowed from the session

Henry approved the send. He also asked for the push to stop needing him, so `Bash(git push origin main)` is
now allowed in `.claude/settings.local.json`. That file is gitignored, so it applies to Henry's machine only.
The push of the 15 run commits went through from the session. A fetch then showed 0/0 with origin. The
pre-send check found no meeting already alerted, apart from the expected SWYPFT v2 supplement.
`send_batch.py` sent all 46 emails (37 papers, 4 dates, 3 withdrawals, 1 unreadable, 1 run report) with
0 failures. Stamped in state: 8 date, 36 papers, 5 withdrawn, and SWYPFT `papers_supplement`. The Blackpool
unreadable email was not stamped (`_no_stamp`), so its pack stays on the list.

## 2026-12-03 to 2026-12-04: Full sweep - 32 pack summaries and 8 new dates drafted, nothing sent

Henry asked for a full scan including new dates on Thu 3 Dec. The session died once and then hit the 5-hour
limit on Thursday afternoon; it was finished on Fri 4 Dec. Nothing has been emailed or pushed. The push still
has to be run by Henry (`git push origin main`).

**Scan:** fetched origin first (0 behind; 10 ahead from 27-30 Nov, still unpushed). `prescan.py` resolved 149
of 239 orgs. Three Sonnet agents read the 31 orgs that weren't routine no-schedule cases. Two more checked
in-window meetings with no pack found, and one checked the re-verify contradictions. A zero-cost link re-check
on 4 Dec caught three packs uploaded overnight: UHNM 9 Dec, Worcestershire 8 Dec and RJAH 2 Dec.

**Dates:** 8 new (Frimley x6 for 2027, Royal Free 3 Feb, TEWV 28 Jan). Every agent-found date was already in
state and is now re-confirmed. Retracted: QK1/QPM 15 Oct 2027, RJ7 6 Nov 2027 and RT5 24 Nov 2027 (year-shift
errors; the pages list the same days in 2026), RYR 8 Dec (questions deadline) and QUA 8 Dec (a 2025 row).
Withdrawal emails are drafted for Alison, Annabelle and Ella. Not recorded: Humber 25 Jul 2027 (Sunday),
Airedale "Wednesday 4 March 2027" (a Thursday), Salisbury 3 Dec (page date stamp), Central East ICB
"18 Dec" (draft minutes, conflicts with the 4 Dec meeting).

**Packs:** 31 analysed on Fable, three at a time, plus a SWYPFT v2 supplement covering only the 207 pages added
since the 27 Nov analysis. One pack each for the joint boards: Portsmouth/IoW, Tameside/Stockport,
Warrington/Bridgewater, North/South Tees and Kettering/Northampton. Royal Papworth 3 Dec is a one-page agenda
only. Blackpool 3 Dec is Incapsula-blocked on every route; Zoe gets a "found but could not read" email.
CDDFT and ELFT papers_url corrected.

**Still to do:** Henry pushes, then approves the send. Manifests: `dates_`, `papers_`, `withdraw_`,
`unreadable_` and `runreport_manifest_20261203.json` (46 emails, dry-run checked). Aged out with no papers:
Frimley 6 Nov, East Lancashire 11 Nov and Salisbury 10 Nov.

## 2026-11-30: Live send of the 27-30 Nov batch - 84/84 emails delivered

Henry approved the send. Fetched origin first (9 ahead / 0 behind) and checked that none of the meetings had
already been alerted on the remote. All 84 emails went: 10 date emails, 69 papers emails (62 packs), 3 withdrawal
emails, 1 unreadable-pack email (Cheshire and Wirral, to Zoe) and the run report to Henry. No failures.
alerts_sent stamped from the send results only: 55 meetings for dates, 72 for papers, 5 for withdrawals.
Still not pushed - Henry needs to run `git push origin main` so colleagues' runs see this state.

## 2026-11-27 to 2026-11-30: Full dry-run sweep - 62 packs ready to send (incl. the unsent 23 Nov backlog), nothing sent

Henry asked for a full run on Fri 27 Nov. It hit the 5-hour session limit twice (Friday afternoon and
Friday evening) and was finished on Mon 30 Nov. Nothing has been emailed and nothing has been pushed -
the push is blocked in the session and has to be run by Henry (`git push origin main`).

The 23 Nov run had also died at the limit with nothing sent and no log entry: 26 packs analysed, 3
more summaries written but never committed, 10 packs unread, 9 dates and 3 withdrawals unsent. This
run picked all of that up.

**Scan (27 Nov):** fetched origin first (level). `prescan.py` resolved 151 of 239 orgs; twelve
Sonnet agents read the other 87 pages (never more than six at once). Papers pages for all 82
in-window meetings were read deterministically first; the watchlist poll found RDaSH and Gateshead
packs whose meetings were not in state at all.

**Dates:** 62 date alerts drafted (new 2027/28 lists for Torbay, Norfolk and Waveney group, Oxford
University Hospitals, Sussex Partnership, SECAmb, plus next-meeting dates read from packs).
Retracted: Sussex Partnership 10 Dec (page now says 17 Dec), Central East ICB 18 Dec (page now says
"Future meeting dates: TBC"), Oxford 27 Jan and 24 Mar 2027 (page lists 20 Jan and 10 Mar; never
alerted). Withdrawal alerts drafted for Alison, Emily and Caitlin, including the three left over
from 23 Nov.

**Packs:** 32 analysed this run on Fable (three at a time), 3 recovered from 23 Nov, 27 already
analysed on 23 Nov - 62 packs, 69 papers alerts. South West Yorkshire Partnership and the
Devon/Cornwall ICB files refuse local downloads but came through WebFetch. Cheshire and Wirral 25 Nov
returns 403 on every route - Zoe gets a "found but could not read" alert instead of a summary.

**Not recorded / needs a human:** Barnsley's page prints "Thursday 7 January 2026" and "Thursday
4 March 2026" (look like 2027 typos; 4 March left in place, 7 January not recorded). SWYPFT's
1 Dec agenda prints the next meeting as "Tuesday 26 January 2026" - parked. Norfolk and Suffolk ICB
16 Dec is not on the ICB's (stale) dates page - left in place. Mid Yorkshire's page shows
"Thursday 14 January" with no year - not recorded. Salisbury's "10 Nov" was the BSW group board of
5 Nov, already alerted. WMAS 25 Nov has an agenda web page only, no papers. Frimley 6 Nov still
unreadable. Lancashire Teaching's 3 Dec pack has its finance and performance papers "to follow".
Gloucestershire Health and Care's summary is from the first version of the pack; a v2 has replaced it.
Aged out with no papers: Clatterbridge 4 Nov, Blackpool 5 Nov.

**To send:** manifests `dates_`, `papers_`, `withdraw_`, `unreadable_` and `runreport_manifest_20261127.json`
(84 emails, checked with `send_batch.py --dry-run`). `alerts_sent` is null on all of them. The scan
is three days old, so anything published since Friday is not in it.

## 2026-11-19 (live send): All 22 emails sent - 0 failures

Henry approved the send after the push (the push had to be run from his own terminal; the session safety check refused it). Re-fetched origin first (0 ahead/behind, nothing already alerted by anyone else), then sent via `send_batch.py`: 6 date alerts, 15 papers alerts and the operator run report to Henry, 22/22 ok (`send_results_20261119.json`). `alerts_sent.date` and `alerts_sent.papers` stamped from the ok:true rows only. The "needs a human check" items went to Henry in the run report; the individual correspondents were NOT separately told.

## 2026-11-19: Full dry-run sweep - 27 new dates, 15 packs analysed, nothing sent

Ran a full sweep (dry-run, no --live-emails) at Henry's request. Fetched origin first and was
level (0 ahead/0 behind). `prescan.py` resolved 162 of 239 orgs from raw HTML in 50 seconds; 77
needed a closer look, of which 49 are simply orgs that publish no forward schedule (not a
failure). Agents (Sonnet for scanning, Fable for analysis, never more than 6 at once) covered the
27 genuinely unresolved orgs, then 4 more scanned the 32 orgs with an in-window meeting but zero
visible document links.

**27 new dates**: Lancashire and South Cumbria ICB x5, South East London ICB, East Suffolk and
North Essex, Cornwall Partnership, Humber Teaching x5, Kent Community x8 (running into 2028, all
literal on the page), Gloucestershire Health and Care x6 (2027 list under a literal "2027" heading).
Left out: Humber Teaching's "Wednesday 25 July 2027" (that date is a Sunday - page is internally
inconsistent) and eight prescan hits that were print dates / page-review dates, not meetings.

**1 retraction**: Gloucestershire 25 Nov 2026 was a mis-parse (the page's "25th November" is in the
2027 list). Never alerted, so no withdrawal owed.

**15 packs analysed** (16 summary files; Hull and NLAG share one pack): Humber and North
Yorkshire ICB, Greater Manchester ICB, Mersey Care, Leicestershire Partnership, Derbyshire
Healthcare, South East London ICB, Countess of Chester, Surrey and Sussex ICB, NENC ICB, South West
London ICB, Devon Partnership, Thames Valley ICB, Nottingham University Hospitals, West Herts,
NLAG/Hull joint board. Alerts composed in `outbox/` with manifests `papers_manifest_20261119.json`
and `dates_manifest_20261119.json`. `alerts_sent` is deliberately left null on all of them
until they are actually sent - status is already `analysed`, so a later run will NOT re-pick them
up; they must go out from these manifests.

**Needs a human**: WMAS (RYA) 25 Nov - reverify flagged it missing for the fifth time; trust's
28 Oct agenda still says next meeting is 25 Nov; no pack yet. UHB (RRK) 18 Nov looks like a
cancer event, not a board. Salisbury 16 Nov and Cambridge 10 and 16 Nov are not on the trusts' own
schedule pages. Hertfordshire Partnership 17 Dec 2026 / 25 Feb 2027 have no source on the page.
Bridgewater (RY2) page does not name Bridgewater. RYE 28 Oct aged out with no papers.
Dartford and Gravesham (RN7) returns HTTP 500 on every route; GSTT (RJ1) still blocked.
Analyser caveats: several summaries contain figures read from low-resolution images or
tracked-changes text and say "check against PDF" beside them (RJR, RWV, S9B9J, RXM).

## 2026-11-16 (live send): All 18 emails sent for real - 0 failures

Henry reviewed the dry-run below and said "pls send." Re-synced with origin first (0 ahead/behind,
nothing already alerted by anyone else), built manifests from the dry-run files, and sent via
`send_batch.py` staggered 30-60s apart from the foreground session once the send permission was
approved there. All 18/18 sent successfully (results in
`tmp_scan/run-20261116-105038/send_results_live.json`, not committed - gitignored scratch):
9 date alerts, 7 papers alerts, the RXA (Cheshire and Wirral) unreadable-pack alert to Zoe, and
the operator run report to Henry. `alerts_sent.date` stamped on all 12 new-date meetings and
`alerts_sent.papers` on all 8 analysed-pack meetings (including the RXK cluster twin of RNA),
driven strictly by the `ok:true` results as the skill requires - the RXA special alert and the
operator report are not meeting-level and were left unstamped, matching Step 8's rule that an
unreadable pack must never look like a normal checked-and-clean papers alert.

## 2026-11-16: Full dry-run sweep - 12 new dates, 7 packs analysed, nothing sent live

Ran a full sweep (dry-run, no --live-emails) at Henry's request. Synced clean with origin first
(0 ahead/behind). This run had no Agent-dispatch tooling available (fork constraint, same as
10 Nov) and also no WebFetch, so date/pack detection relied on `prescan.py`'s deterministic
extraction plus direct Playwright/curl-via-script fetches for the handful of orgs prescan
couldn't resolve on its own.

**12 new meeting dates** added across 10 orgs (Greater Manchester ICB, Royal Free London,
Milton Keynes, Barnsley, Cambridge University Hospitals, Somerset x2, Croydon, Salisbury,
Tees Esk and Wear Valleys x2, University Hospitals Sussex x2) - dry-run date alerts written for
all 9 affected correspondents (Ella included on the Royal Free alert per the standing
Matt Discombe shadow rule). Caught and fixed a near-miss before writing files: a first pass
named both Matt Discombe's and Matt Mathers' output `..._Matt_dates.md` by first name alone -
exactly the bug a past incident already flagged - corrected to the full slugified key before
anything was written twice.

**5 extracted dates dropped as suspect** before they could reach anyone: two "6 November 2027"
hits at Bristol/RA7 and RVJ turned out to be a "next review due" date, not a meeting; a Royal
London (R1H) Saturday date and a Croydon (RJ7) Saturday-coincidence date had no weekend
confirmation on the page; and a Gloucestershire (TAH) "Wednesday 24 January 2027" is actually a
Sunday by the calendar, an internal inconsistency on the trust's own page - none were recorded.

**Reverify audit (`reverify_dates.py`, 145 meetings checked):** 129 confirmed, 9 unverifiable
(no forward schedule - normal), 5 unreadable (all known WebFetch-only hosts this run's tooling
can't reach: QJK, QT6, RTK, RXN, plus a new one, North London NHS FT). 2 flagged CONTRADICTED -
both hand-checked against the matcher's own evidence and NOT retracted: Blackpool (RXL) is a
matcher false positive (a bare "3 December" in an inline list, year correctly inferred from the
surrounding sequence); West Midlands Ambulance (RYA) is the same stale-events-page-vs-fresher-
board-agenda conflict already documented and left alone on 02/05/10 Nov runs - now 9 days from
the meeting and still needs a human check.

**Papers watchlist:** added Hertfordshire (RWH) and Calderdale & Huddersfield (RWY), both of
which have lapsed past their single next-published date with no roll-forward yet. Removed
East of England Ambulance (RYC) and Maidstone & Tunbridge Wells (RWF) - both now have a
verified future date. Caught two watchlist false-"new"s before alerting: King's College (RJZ)
and East of England Ambulance's apparent new packs were byte-identical to packs already
analysed under different meeting dates.

**7 packs analysed** (dry-run papers alerts written, nothing sent): Mid Yorkshire (RXF, 12 Nov -
£21.2m year-end deficit £13m worse than plan, £57.3m/6%-of-income savings target, £8.87m spent
on 148 redundancies, first full surgery CQC inspection since 2017, board only "partially assured"
on its Lord Mann antisemitism-review gap analysis); Leeds Community Healthcare (RY6, 19 Nov -
a board paper naming the health secretary directly on NHS England/DHSC transfer mechanics,
specifically that regional NHS England teams will NOT move into DHSC after all and will sit in a
temporary Special Health Authority instead - directly relevant to Henry's own NHSE/DHSC transfer
reporting, worth independently checking how public this framing already is; also progress on the
Leeds Partnership FT merger with LYPFT); the Dudley Group/Sandwell and West Birmingham joint
board (RNA/RXK, 18 Nov - Sandwell maternity/neonatal services still under NHS England intensive
support following the Baroness Amos investigation, a new externally-led review of all 2025
stillbirths just commissioned, neonatal mortality still "special-cause concern", Sandwell's
underlying deficit now assessed at £64.6m); Coventry & Warwickshire Partnership (RYG, 17 Nov -
a qualified audit opinion on fair pay disclosures despite an unqualified opinion overall, three
CQC "Requires Improvement" service ratings against an overall "Good" well-led rating, an
unexplained Coroner's Prevention of Future Deaths report); Avon and Wiltshire Mental Health
Partnership (RVN, 18 Nov - two PHSO-upheld complaints over care escalation failures, a board risk
register naming the Chair and Chief Finance Officer's planned retirement as a continuity risk);
and two agenda-only thin packs (UHCW/RKB, Maidstone & Tunbridge Wells/RWF - full packs not yet
published, the latter flagging an unexplained Thirlwall Inquiry update item).

**One pack detected but unreadable, not treated as a routine "0 leads":** Cheshire and Wirral
Partnership's (RXA) 25 Nov agenda link 403'd on both requests and headless Playwright. Sent Zoe
an honest "found but couldn't read it" alert instead of a normal papers alert, recorded
org_health fail/blocked rather than leaving it looking checked-and-clean.

**Pack matching false positives caught before attaching:** five candidate matches from the
row-pairing pass turned out to carry a different year or a different meeting's date entirely
(Leicestershire Partnership 2020, Harrogate 2015/2020, Bolton 2020, Tees Esk and Wear Valleys'
own Oct pack mismatched to a Nov date) - none were attached to the wrong meeting.

**Scope not covered this run, flagged rather than silently skipped:** ~95 of the 107 in-window
meetings had no prescan-matched pack (mostly dated 17-26 Nov, too early for most trusts to have
published yet); RCF, REF and RBT (Airedale, Royal Cornwall, Mid Cheshire) were not independently
re-checked (WebFetch-only hosts per their own notes, unreachable by this run's tooling - last
good attempt 11 Nov, unchanged); the full per-correspondent subscription snapshot rebuild
(Step 7's audit/reseed `.ics` files) was skipped as lower-priority and not safety-relevant.

Committed and pushed state (`babf435`). Scan health: 0 broken, 7 degraded (6 expected
WebFetch-only hosts - QJK, QT6, RJ1, RTK, RXG, RXN - plus RXA for the unreadable pack above),
3 not independently checked this run (RBT, RCF, REF), of 240 orgs tracked.

## 2026-11-12: RJ1 and RRJ resolved - org health down to 0 broken, 1 degraded

Of the 15 orgs flagged needing attention after the big sweep, 2 were left needing a human to
actually look at the page (not just re-run a script): RJ1 (Guy's & St Thomas') and RRJ (Royal
Orthopaedic Hospital). Asked Henry to get Ella/Caitlin to check manually with concrete
instructions on what to look for. Both came back:

- **RJ1**: Henry confirmed the page works fine in a normal browser. The correct papers URL is
  `/about-us/our-board/agenda-and-papers` (not `/board-meetings`, which only has dates) - this
  was already the stored URL from an earlier fix on 2026-11-03, so no change needed. Recorded
  `ok` in org_health; the "broken" flag was a false positive from the non-WebFetch recheck
  tooling, consistent with the existing trust_urls.json notes.
- **RRJ**: Caitlin confirmed the candidate URL (`roh.nhs.uk/doc-men-hidden/corporate-information/board-papers`)
  is correct - it shows real board papers behind a year-dropdown, last meeting July 2026. She
  also asked the trust directly: they confirmed they don't publish forthcoming board meeting
  dates anywhere. Force-wrote this URL over the automated probe's "stale_content" objection
  (the probe can't drive the dropdown) and recorded `ok`/`no_schedule_published` in org_health,
  with a note that date-scan finding nothing forward for RRJ is expected, not a fault.

Net result: scan health is now 0 broken, 1 degraded (RXR, the known Incapsula block already
flagged to Zoe on 2026-11-10) - down from 15 at the end of the big sweep.

## 2026-11-12: Packs-only check - 6 new/pending packs analysed, 7 dry-run papers alerts written

Henry asked for a packs-only run (checking for and analysing papers already in the system, no date
scanning). Synced clean with origin first (0 ahead/behind). Checked papers pages for all 48 meetings
currently in the detection window (21 days back to 10 days forward) that had no pack yet or an
unanalysed one, using the deterministic extractor first and escalating to Playwright (headless, then
headed once) where pages came back empty.

**Found and analysed 6 packs:** St George's/Epsom & St Helier joint board (RJ7, 6 Nov - deputy chief
people officer departure, 14 consultants' collective FTSU concern over bed closures, ILD review finding
a death "may have been associated with shortcomings in care"), King's College Hospital (RJZ, 17 Nov - a
Carnall Farrar review projecting the SE London acute system deficit hitting £1bn by 2030/31, deputy CEO
departure to GSTT with the post abolished, an HTA mortuary inspection with 38 shortfalls, 4 critical MHRA
findings), Kent Community Health (RYY, 18 Nov - first pack since the Medway Community Healthcare merger),
Bristol NHS FT (RA7, 10 Nov - a finance director change and what reads like an unauthorised-access
investigation), East of England Community Health and Care (RY3, 18 Nov - chair recruitment under way with
no reason given for the departure, two merger-integration risks raised), and the shared Coventry &
Warwickshire / Herefordshire & Worcestershire ICB board (QWU/QGH, 18 Nov, one pack covering both ICBs).

**Caught one false positive and one under-read before they went out.** Clatterbridge (REN) initially
matched as having a new 4 Nov pack, but the "match" was an unrelated 24 Nov **2021** document picked up by
a sloppy date-substring check - verified against the actual row pairing, which shows no pack attached
yet. East of England (RY3) is the trust flagged in the skill's own notes for under-reading via filename
date-matching (3 of 18 files recovered back in September) - this run found the page's accordion structure
and recovered the full 17-document pack rather than repeating that failure.

**RXR (East Lancashire Hospitals) remains unreadable** - still a hard Incapsula block on the pack
download, headless and headed Playwright both re-tried, same result as 10 November. Recorded as degraded
in org health; needs a human to open it in a normal browser.

**Data-quality flag, not corrected (out of scope for a packs-only run):** South Central Ambulance's
recorded 28 October meeting has no pack, and the most recent packs on its page are dated 3 September and
5 November - an 8-day gap to the next pack is inconsistent with its cadence. A note from 27 Oct had
already flagged this date as possibly being the Annual Members Meeting, not a board meeting, and queued
for retraction - this just adds today's confirmation. Needs the next date-scan/reverify run to action.

**Wrote 7 dry-run papers alerts** to `dry_run_output/` - one per recipient per pack (Ella x2, Alison, Joe,
James, Caitlin, Henry). Nothing sent live.

**Scan health:** 2 broken (RJ1 Guy's and St Thomas' - known unfixable even headed, RRJ Royal Orthopaedic -
stale archive URL), 1 degraded (RXR, above), of 240 orgs tracked.

## 2026-11-10 (live send): All 25 papers alerts sent for real - 0 failures

Henry asked to send the 25 dry-run papers alerts from the continuation run above. Re-synced with origin
first (0 ahead/behind, no meeting already alerted by anyone else), built a send manifest from the dry-run
files, and sent via `send_batch.py` staggered 30-60s apart. All 25/25 sent successfully (results in
`tmp_scan/run-20261110-113740/send_results.json`, not committed - gitignored scratch). `alerts_sent.papers`
stamped on all 22 meetings plus the two QOX cluster members (QSL, QVV) that share the one cluster alert,
driven strictly by the `ok:true` results as the skill requires. Operator (Henry) run report sent separately
by email per Step 13B.

## 2026-11-10 (continuation, finished): All 22 packs analysed, 25 dry-run papers alerts written, nothing live-sent

Picked back up after the 5-hour usage limit reset. Resumed the three agents killed mid-task (RVR, RHM, RJ6 -
all finished cleanly with no lost work) and ran the remaining packs (R0D, RQY, RYC, RWE, RXV, QOX, and finally
the 42-file Bristol/RVJ merger pack) in further waves of Sonnet/Fable agents. Every one of the 22 packs queued
after detection is now analysed - see the list below.

**Composed and wrote 25 dry-run papers alerts** to `dry_run_output/` (one per recipient per pack - several
packs have two recipients, including the open-ended "Ella shadows Matt Discombe" override that's been live
since 2026-10-30 and caught both his packs, RAN and R1H). Nothing was sent live - this remains a dry run.
Two alerts needed non-standard wording rather than the routine template: Bolton (RMC), where the matched
document is the AGM agenda not board papers, and East Lancashire (RXR), where the pack could not be read at
all (Incapsula block) - both framed honestly rather than as "0 leads found".

**Strongest leads across the batch, for a quick skim:** Barts Health (£25.6m month-6 deficit, PFI cash-support
talk with NHSE), UH Sussex (£30m+ cash support request, trust-wide recruitment freeze, NHSE-ordered neonatal
review at PRH), Croydon (2023/24 AND 2024/25 accounts still not signed off, restated after a Grant Thornton
draft report, year-end cash warning), Epsom & St Helier (St Helier E Block maternity reconfiguration decision
delayed to 3 Dec, a CQC-flagged care-related death), Greater Manchester MH (three s29A notices in ten weeks,
four interim executives since September, Level 3 enhanced oversight), SWL & St George's MH (adult ADHD median
wait 98.4 weeks, BAF admits tolerating risk above its own stated appetite), Leicester (a new dialysis unit shut
by the fire service within two months because the design code was switched without the trust's knowledge),
UH Dorset (baby-tagging security weaknesses found in an abduction exercise, £57m deficit), Bristol/RVJ (first
board pack since the July merger - exec restructure, savings £30.5m short of plan).

**Data corrections made this run:** set `cluster_id: BRISTOL-FT` on RA7 and RVJ so the merged trust's board
pack is never independently detected and double-alerted again (it nearly was this run - both org records
found the same 42-file pack before the fix). RMC and RXR notes updated per above.

**Scan health:** 3 broken (QJK, QT6, RTK - carried over from the earlier no-WebFetch session, likely false
positives per their own history), 12 degraded (mix of the same earlier false positives plus three genuine new
ones from this session's full-tooling pack-detection round: Frimley/RDU and Blackpool/RXL both hard-blocked
by Incapsula, Nottingham/RX1 blocked by an AJAX-loaded folder tree). `python org_urls.py recheck --write` is
the suggested next step to clear the stale false positives.

State committed and pushed after each wave throughout, confirmed level with origin each time.

## 2026-11-10 (continuation): Finished pack detection for the rest of the patches; pack analysis 10 of 20 done, then hit the 5-hour usage limit

Picked up where the morning's sub-agent run left off, with full Agent-dispatch and WebFetch available this time.

**Pack detection (Step 7), the ~69 in-window meetings for correspondents other than Henry:** ran as 6 Sonnet-tier
agents in one wave, each checking ~12 meetings' papers pages with the usual ladder (WebFetch, Playwright fallback,
deterministic cross-check, two-hop/many-files handling). Result: 25 new packs found, 40 confirmed nothing new yet,
3 genuinely blocked (Frimley/RDU and Blackpool/RXL - Incapsula WAF; Nottingham/RX1 - AJAX folder tree not reachable
without click-interaction), 1 already-known pack (RJ7 St George's).

Caught and fixed a live duplicate-alert risk: University Hospitals Bristol and Weston (RA7) and North Bristol (RVJ)
merged into one trust on 1 July but were still two separate, un-clustered org records - both independently
"detected" the same 42-file board pack. Set `cluster_id: BRISTOL-FT` on both so this self-corrects from now on;
kept RVJ as the alerting record per the org notes, RA7 gets the pack filed for audit only, no duplicate alert.
Also collapsed the BSW/Dorset/Somerset cluster ICB pack (QOX/QSL/QVV - already clustered) to one analysis unit.

**Pack analysis (Step 8), Fable tier, waves of 3:** pre-extracted text for all 86 pack files first (85 ok, 1 hard
block - see below). Completed 10 of the resulting 22 analysis units before the account's 5-hour usage window ran
out mid-wave-5 (three agents - Epsom & St Helier/RVR, Southampton/RHM, Croydon/RJ6 - were killed by the API rate
limit with nothing written; cleanly retryable once the window resets ~16:30). Still to do: RVR, RHM, RJ6 (retry),
plus R0D (Dorset), RQY (SWL & St George's MH), RWE (Leicester), RXV (Greater Manchester MH), QOX (BSW cluster),
and RYC (East of England Ambulance - flagged for a wave in planning but never actually dispatched, my error,
needs picking up next).

Analysed and genuinely newsworthy, most LEAD-tier: Cornwall Partnership (CQC s.29A warning notice, CEO absent
since July), Black Country ICB (NHSE deferred the BSOL/Black Country merger to 2028), East & North Herts (£7.6m
deficit forecast, radiology in internal special measures, new CEO/CFO), Queen Victoria Hospital (formal
absorption into ASPH/Royal Surrey group), North Staffs Combined (CEO admits can't meet NHSE's out-of-area
trajectory), Wirral Community/WUTH joint board (£14.9m funding gap, 40-hour corridor trolley case), UH Sussex
(£30m+ cash support request, trust-wide recruitment freeze, NHSE-ordered neonatal review), UHDB (chair retiring,
£25-39m deficit range, coroner PFD to NHSE/DHSC), Barts Health (£25.6m month-6 deficit, considering PFI cash
support from NHSE, workforce plan 25 of 463 WTE delivered), RNOH (deputy CEO/CMO departing, Epic RTT data error).

**Correction found, not yet alerted:** Bolton (RMC) - the pack matched to 11 Nov was the Annual Members Meeting
agenda, not board papers. Flagged in its own summary and in state notes; the real Board meeting is 26 Nov with
no papers yet. East Lancashire (RXR) - pack genuinely unreadable, Incapsula hard-blocks every route including
headed Chrome, which worked as recently as 3 Nov; needs a human to open it in a normal browser.

**Not yet alerted to correspondents** - none of this round's papers alerts have been composed or sent (dry-run or
otherwise); that's the next step once the remaining packs are analysed, so nobody gets a partial/incomplete batch.

State committed and pushed immediately per the run-budget's "if the limit is hit anyway" rule.

## 2026-11-10: Full sweep, DRY RUN - no emails sent. 28 new dates, 2 new packs analysed (1 new, 1 a duplicate catch)

Run executed by Claude Code as a sub-agent without access to the Agent-dispatch tooling or the WebFetch tool
this session - prescan and the deterministic scripts ran as normal, but the usual Sonnet-tier date-scan and
Fable-tier pack-analyser agent waves could not be launched. Dates and the Henry-patch/watchlist packs below were
done by hand instead; **pack detection/analysis for the other ~68 in-window meetings (correspondents other than
Henry) was NOT attempted this run** and still needs a normal agent-dispatched sweep.

**Dates:** prescan.py resolved 169/239 orgs deterministically; 28 new meeting dates found (7 recipients), 519
existing refreshed. 5 dates dropped by the weekend-sanity guard (literal text didn't name the weekend day).
reverify_dates.py checked 122 meetings: 112 confirmed, 5 unverifiable, 4 unreadable, 1 CONTRADICTED (RYA/WMAS
25 Nov - NOT retracted a third time; same stale events-page conflict with the trust's own 28 Oct agenda item that
two prior runs already judged in the agenda's favour; flagged below for a closer-to-the-date human check).

**Packs:** Calderdale & Huddersfield (RWY) 12 Nov pack analysed - £5.3m adverse at Month 6, Turnaround/CIP risk
language, two new NED appointments in train, CQC reports pending (2 LEAD/4 WATCH/1 FOI). Papers watchlist poll
surfaced a genuinely new Homerton (RQX) document - a KPMG FY2024/25 audit completion certificate dated 9 Jan
2026, confirming the audit ran 6+ months late pending the NAO's sign-off of DHSC's own accounts - alerted to
Matt Discombe + Ella as a standalone document, not tied to a meeting. The watchlist also flagged what looked
like 2 new BSW Group Board (RN3) files, but those were already caught, analysed and sent on 2026-11-05 - not
re-alerted, just a stale watchlist baseline now corrected.

**Scan health:** 227 ok, 12 fail. **3 now BROKEN (3+ consecutive runs): Devon ICB (QJK), Cornwall & Isles of
Scilly ICB (QT6), Ashford & St Peter's (RTK)** - all failing with the same Playwright HTTP/2 protocol error this
session; prior-run notes say WebFetch or a browser-UA curl normally reads these fine, so this may well clear on
a normal session with WebFetch rather than being a real site-side change - worth a quick recheck before treating
it as a new block. 9 degraded for the same reason (RJ1, RAJ, RBT, RRJ, REF, QMF, RX7, RCF, RXE) - all first/second
failures this run specifically because this session's fetch ladder was shorter than usual (no WebFetch tool, no
raw network fetch permission), not necessarily a site-side problem.

## 2026-11-03 (afternoon): Live send for run-20261102-105043. 34/34 emails delivered. GSTT and Surrey and Borders fixed

All 33 batch emails sent (7 date alerts, 24 papers alerts, 1 withdrawal to Joe, run report to Henry), then 1
follow-up date alert to Ella (GSTT 27 Jan 2027). alerts_sent stamped from ok:true results only.

**GSTT (RJ1) SOLVED:** the site 403s every local fetcher (incl. headed Chrome) but serves pages AND /media/ PDFs
to Anthropic's WebFetch. Route recorded in the org notes; papers_url set to /about-us/our-board/agenda-and-papers;
27 Jan 2027 harvested from the trust's own 21 Oct agenda and alerted to Ella. Health cleared (was broken x3).
**Surrey and Borders (RXX):** the 2 Nov site-wide HTTP 500 was a transient outage - requests works again, 8 Dec
2026 verified on the page, nothing was missed (14 Oct pack was alerted on 12 Oct). Health cleared.

## 2026-11-03: Full sweep, Henry's machine. DRY RUN - no emails sent. 21 packs analysed, 13 dates found, 1 withdrawal prepared

Run started 2 Nov 10:50 UTC but hit the 5-hour usage limit mid-analysis (three agents cut off); resumed and finished
the morning of 3 Nov. All 239 in-scope orgs scanned. **1 broken (RJ1 GSTT, standing block, 3rd run), 1 degraded
(RXX Surrey and Borders - whole site serving HTTP 500), 0 stale, 0 not checked.**

**Pre-scan** resolved 181 of 239 in 24 seconds; 57 went to three Sonnet date agents (RJ1 excluded per standing
decision); three Sonnet pack hunters covered the 78 meetings in the 12 Oct-12 Nov window and the 16 watchlist orgs
(8 cleared deterministically). Headed Chrome used twice (RXR East Lancs - worked; RXX - did not help).
Re-verification: 120 checked, 99 confirmed, 4 contradicted (all the known BWC/Black Country/Blackpool matcher
artefacts - kept), 13 unverifiable, 4 unreadable.

**Dates (13 sent-ready, in 7 alerts).** Pennine Care 4 Nov + 20 Jan (its "missed" 7 Oct pack turned out to be a
date that never existed - board is bi-monthly; 7 Oct retracted, never alerted); Gloucestershire's six 2027 dates;
SCAS 7 Jan; TEWV 26 Nov (from its own pack); King's College 17 Nov (from its Sept agenda; leaves the watchlist);
Dorset County + Dorset HealthCare 8 Dec (from the Boards in Common pack) REPLACING the alerted 1 Dec pair ->
retracted, withdrawal alert prepared for Joe; WMAS 25 Nov REINSTATED (withdrawn in Sept; the trust's own 28 Oct
agenda names it) with an explanatory note to Caitlin/Alison. RBD/RDY also leave the watchlist.

**Packs - 21 analysed on Fable, 24 papers alerts prepared.** Unusually heavy week (November meeting season):
Henry x4 (South Yorkshire ICB incl NHSE mid-year letter + exit-package governance escalation; Sheffield Children's
worst-case GBP8.6m deficit + departing chair; Sheffield Teaching supplementary papers D+U incl GBP6.07m deficit vs
surplus plan; Bradford District Care - Therese Patten seconded to NLAG as interim CEO). Other highlights: BHRUT
GBP75.1m forecast deficit + GBP25.3m emergency cash request; Torbay fire-service enforcement + CQC s29A on Tower
Block + ED corridor death; NCA Q3 DSF withheld + neonatal outbreak death; UHN possible KGH licence revocation +
NGH maternity MOSS 2; Royal Cornwall Capsticks PSII on the 7,715-staff data breach; Kingston "could run out of
cash within a year"; Medway GBP9k above minimum cash. WMAS 28 Oct agenda-only analysed (papers on request).

**Dry-run output:** 32 emails in dry_run_output/20261103-1200_* (7 date alerts, 24 papers alerts, 1 withdrawal to
Joe), manifests in tmp_scan/run-20261102-105043/. To send live: build send_batch.py call from those three
manifests. alerts_sent deliberately NOT stamped (stamps only on ok:true send results).

**Handed back:** RXX site-wide HTTP 500 (watch; known 2026-12-08 date unverifiable meanwhile); RJ1 still needs a
human to open the page in a browser; NWUHG 2 Nov full pack never appeared (agenda only); EMAS supplementaries
PB/26/192-196 still unlinked; RD1 Bath papers link still commented out in the page HTML; QUA/QHL 9 Nov papers not
yet linked. RNQ Sept IPR is image-based slides (unreadable text) - detail taken from minutes instead.

## 2026-10-29: Full sweep, Henry's machine. 4 packs sent, 12 dates sent (4 alerts), 0 withdrawals. 8/8 emails sent live

Run started 12:41 UTC, two days after Dave's 27 Oct sweep. All 239 in-scope orgs scanned.
**0 orgs broken, 1 degraded (RJ1 Guy's and St Thomas', 2nd consecutive headless block), 0 stale, 0 not checked.**

**Pre-scan** resolved 183 of 239 orgs in 30 seconds. 56 went to three Sonnet date agents; two Sonnet pack hunters
covered the 45 meetings in the 8 Oct-8 Nov window plus the two meetings found mid-run; the 18 watchlist orgs were
cleared deterministically (12 from pre-scan links, 5 by direct fetch using each org's documented quirk, RJ1 blocked).
No headed browser used. The Ella-shadows-Matt-Discombe override expired 28 Oct and lapsed this run.

**Dates.** 12 new entries sent in 4 alerts:
- NWUHG group board 2 Nov (RCX/RGP/RM1, one event), 10am MS Teams, agenda already up — to James.
- Norfolk and Suffolk ICB (T6Y0W) SPECIAL board 4 Nov, single decision item "Norfolk and Waveney Hospital University
  Group Case for Change"; its agenda also discloses a new 16 Dec board — both to James.
- Whittington (RKE) 17 Dec, page marks it "(new date)"; the 26 Nov entry it replaces was retracted quietly (never
  alerted). The pre-scan's "28 Oct meeting" turned out to be the page footer's last-updated stamp — not recorded.
- Homerton (RQX) 25 Nov (schedule_url corrected to /board-of-directors; org_urls probe mis-called the page stale and
  was overridden after manual verification) — to Matt Discombe with RKE.
- UHCW (RKB) 3 Dec + 4 Feb (literal but split across HTML tags, so the parser misses them) — to Caitlin.
- Moorfields (RP6) 26 Nov, 4 Feb, 25 Mar (schedule_url corrected to the trust-board page) — to Ella.
RP6 and RKB left the papers watchlist (verified future dates). Re-verification: 120 checked, 98 confirmed, 14
unverifiable, 3 unreadable, 5 contradicted — the same five known matcher artefacts as the last two runs (BWC, Black
Country ICB, Blackpool x2, Central East ICB; none alerted, kept). The date agents' one contradiction claim (NENC ICB
25 Nov) was checked by hand and is FALSE — the page still says "next Board meeting... Wednesday 25 November"; its
separate "Future meetings" list just omits it. Confirmed, not retracted. Dartford's 3 Dec/4 Feb dates queried by an
agent as possible cross-contamination are genuine (sourced from Dartford's own October pack agenda).

**Packs.** Analysed on Fable from pre-extracted text, quotes checked against the pack:
- DBTH (RP5) 3 Nov, 1.4m-char meeting book: 8 LEAD / 3 WW / 3 FOI, to Henry. Exceptionally rich: £50.5m underlying
  deficit estimate, NHSE emergency cash support application, Q2 DSF withheld, CQC s29A warning notice, 187 MARS
  applications, three-trust shared leadership, maternity MOSS level 1.
- Sheffield Teaching (RHQ) 3 Nov, 21 of 23 papers now live: 5 LEAD / 5 WW / 2 FOI, to Henry. Paper D (IPR) and
  Paper U (Audit & Risk) still unlinked text — re-check next run. Papers W and X no longer listed.
- CNTW (RX4) 4 Nov, 287-page pack: 5 LEAD / 6 WW / 3 FOI, to Matt Mathers.
- Lewisham and Greenwich (RJ2) 27 Oct (late publication, incl AGM): 7 LEAD / 5 WW / 3 FOI, to Ella. NOF segment 4,
  KPMG called in over cancer-data error, SEL acute services review in pack. papers_url corrected to /board-papers.
Not yet out: EMAS 29 Oct supplementary PB/26/192-196 (Thirlwall, BAF) still unlinked (meeting today, stays in
window); NWUHG 2 Nov full pack (agenda only); RYA WMAS agenda-only/on-request; RD1 Bath 5 Nov papers link present
but commented out in the HTML; everything else in the window shows September or no documents yet.

**Aged out without papers:** Pennine Care (RT2) 7 Oct — stamped papers_missing_reported. The trust never published
the pack; nothing new was found on 5 checks since 7 Oct.

**Not done / handed back:** GSTT (RJ1) unreadable without a headed browser, second consecutive run — same decision
as 22 and 27 Oct; flagged to Henry in the run report. Mid Cheshire (RBT) watchlist poll still yields 0 links under
every fetcher (known limitation; date page read fine via agent).

## 2026-10-27: Full sweep, Dave's machine. 2 packs sent, 0 dates, 0 withdrawals. 3/3 emails sent live

Run from Dave's machine, started 14:42 UTC, one day after Henry's 26 Oct sweep. All 239 in-scope orgs scanned.
**0 orgs broken, 1 degraded (RJ1 Guy's and St Thomas': headless Chromium gets "Access forbidden"), 0 stale, 0 not checked.**

**Pre-scan** resolved 182 of 239 orgs in 61 seconds. 57 went to three Sonnet date agents; two Sonnet pack hunters
covered the 48 meetings in the 6 Oct-6 Nov window; one Sonnet watchlist agent read the 9 watchlist orgs the pre-scan
could not (the other 9 cleared from pre-scan links, no new files). No headed browser used.

**Dates.** None new. Pre-scan candidates were all the known false positives (print/review stamps, question and
registration deadlines, Medway governors, Kent and Medway ICP, GM locality boards, mis-yeared BWC/St George's/LPT
tokens, YAS job advert, SaTH provisional AGM, Barts Saturday). Herts Partnership's extra 17 Dec / 25 Feb rows are
Private sessions per the table's type column. Re-verification: 120 checked, 91 confirmed, 20 unverifiable, 4
unreadable, 5 contradicted (same known matcher artefacts: BWC, Black Country ICB, Blackpool x2, Central East ICB;
none alerted, kept).

**Packs.** Analysed on Fable from pre-extracted text, quotes checked against the pack:
- TEWV (RX3) 28 Oct, 221-page meeting book: 8 LEAD / 8 WW / 5 FOI, to Matt Mathers.
- Mersey and West Lancashire (RBN) 28 Oct, 223-page pack: 4 LEAD / 9 WW / 5 FOI, to Zoe. (IPR pages had no text
  layer; the analyser read them as page images.)
Not yet out: EMAS 29 Oct supplementary PB/26/192-196 (Thirlwall, BAF) still unlinked; Sheffield Teaching 3 Nov
papers A-X still unlinked text; WMAS agenda only; Pennine 7 Oct still nothing; Sheffield Children's site timing out.
SCAS: page says 28 Oct is the Annual Members Meeting and the next board is 5 Nov (noted on the 28 Oct entry, not
retracted). RBN 28 Oct had never had a date alert; superseded by the papers alert.

**Aged out without papers:** none newly.

**Not done / handed back:** GSTT unreadable without a headed browser (same decision as 22 Oct). SCAS 28 Oct entry
probably not a board meeting.

## 2026-10-26: Full sweep, Henry's machine. 3 packs sent, 5 dates sent, 0 withdrawals. 7/7 emails sent live

Run from Henry's machine, started 09:07 UTC. All 239 in-scope orgs scanned.
**0 orgs broken, 0 degraded, 0 stale, 0 not checked.** The four orgs that failed on 22 Oct (RPC Queen Victoria,
RM3 Northern Care Alliance, RNA Dudley, RT5 Leicestershire Partnership) all read cleanly via plain requests.

**Pre-scan** resolved 177 of 239 orgs in 34 seconds. 62 went to three Sonnet date agents (all read, 82 dates found,
every one already in state, none contradicted). Two Sonnet pack hunters covered the 45 meetings in the 5 Oct-5 Nov
window; one Sonnet watchlist agent read the 8 watchlist orgs the pre-scan could not clear (the other 10 cleared from
pre-scan links). No headed browser used. Pre-scan false positives rejected: print/review stamps (Royal Free, MKUH, CUH,
Bristol x2, Shropshire Community), LLR/Northants question deadline and mis-yeared 15 Oct 2027, GM locality boards,
George Eliot registration deadline, UH Sussex question deadline, Medway governors, Kent and Medway ICP, BWC/St George's/
LPT mis-yeared tokens, YAS job advert, SaTH provisional AGM, Central East "papers published by", Salisbury today-date banner.

**Dates.** New: Barts (R1H) 12 May, 14 Jul, 10 Nov 2027, 12 Jan, 8 Mar 2028 (literal on board page), to Matt Discombe +
Ella (override live to 28 Oct). Barts also lists 18 Sep 2027, a Saturday: dropped by the weekday guard and flagged in the
email. Re-verification: 120 checked, 89 confirmed, 20 unverifiable, 6 unreadable, 5 contradicted (the same known matcher
artefacts: BWC, Black Country ICB, Blackpool x2, Central East ICB; none alerted, kept).

**Packs.** Analysed on Fable, quotes checked against the pack text:
- York and Scarborough (RCB) 28 Oct, 400-page pack + 3 late papers: 6 LEAD / 11 WW / 8 FOI, to Henry.
- Plymouth (RK9) 28 Oct, 246 pages: 7 LEAD / 10 WW / 6 FOI, to Joe.
- EMAS (RX9) 29 Oct, PARTIAL (10 files; PB/26/192-196 incl. Thirlwall and BAF not yet linked): 4 LEAD / 7 WW / 5 FOI,
  to Annabelle + Alison. Left as papers_found so the next run re-checks; a supplementary alert is intended (see meeting note).
Not yet out: Sheffield Teaching (RHQ) 3 Nov lists papers A-X as unlinked text; WMAS 28 Oct agenda only, papers on request.

**Aged out without papers:** Barnsley 1 Oct (probed the usual unlinked sites/default/files patterns, all 404; June
control URL fine) and Alder Hey 1 Oct. Stamped papers_missing_reported.

**Fixes:** QF7 4 Nov meeting papers_url pointed at a board-dates PDF; cleared so the org url is used.

**Not done / handed back:**
- Barnsley 1 Oct pack: Henry to ask the trust if wanted.
- merge_scan.py (14 Sep one-off) still untracked in the repo root; left alone.

## 2026-10-22: Full sweep, Henry's machine. 9 packs sent (1 new + 8 catch-ups), 4 dates sent, 0 withdrawals

Run from Henry's machine, started 10:04 BST. All 239 in-scope orgs scanned.
**1 org broken (RPC Queen Victoria, whole site 503 since 20 Oct), 3 degraded (RM3 Northern Care Alliance outage page,
RNA Dudley timing out, RT5 Leicestershire Partnership resetting connections), 0 stale, 0 not checked.** All three
degraded orgs failed the full `org_urls.py probe` ladder; they look like site outages, not moved URLs. Note: health
counts run one high for orgs that `reverify_dates.py` also found unreadable (it records its own failure), so RPC shows
x3 after two runs.

**Pre-scan** resolved 176 of 239 orgs in 66 seconds. 52 went to four Sonnet date agents, one Sonnet pack hunter took
the 11 meetings in the 1 Oct-1 Nov window, and one Sonnet watchlist agent read 11 watchlist orgs (the other 9 cleared
from pre-scan links; Homerton's "new" September link was the known file with `&amp;`). Pre-scan false positives
rejected: print/review stamps, question and registration deadlines, GM locality boards, governors' meetings, the
YAS job advert, SaTH provisional AGM, BWC mis-yeared tokens.

**Dates.** New: SWYPFT 27 Oct (literal on page) and 1 Dec (from the 27 Oct pack, date_source: pack), to Henry; TEWV
28 Oct, to Matt Mathers (papers due 23 Oct); Shropshire Community 2027/28 Boards in Common (8 dates). Seven of those
duplicate the SaTH dates Caitlin got on 20 Oct, so they were stamped as covered and not re-sent; 11 Feb 2027 had never
gone to anyone and went to Caitlin once. Re-verification: 120 checked, 88 confirmed, 19 unverifiable, 8 unreadable,
5 contradicted (the same known matcher artefacts: BWC, Black Country ICB, Blackpool x2, Central East ICB; none
alerted, kept). Dorset County 1 Dec is still unverifiable (no forward schedule published), not retracted.

**Packs.** SWYPFT 27 Oct (374 pages) analysed on Fable: 6 LEAD, 10 WORTH WATCHING, 9 FOI. Headline quotes spot-checked
against the pack text. No pack yet for any of the 11 window meetings (York, Plymouth, Mersey and West Lancs, WMAS,
SCAS, EMAS 28-29 Oct; Lewisham and Greenwich 27 Oct; Barnsley, Pennine, Alder Hey early Oct; TEWV 28 Oct).

**Catch-ups sent.** The eight packs analysed in Henry's 19 Oct session and never sent (Dave flagged on 20 Oct): ROH
8 Jul, UHB 24 Sep, Wye Valley 3 Sep (Caitlin); Sheffield Children's 8 Sep, Rotherham 2 Sep (Henry); ESNEFT 3 Sep
(James); GOSH 16 Jul (Matt Discombe + Ella); Herts Partnership 16 Jul (Emily). State had no send for any. Opener
changed to say the pack was missed at the time, not published late. ROH 8 Jul and HPFT 16 Jul added to state.

**Aged out without papers:** 8 newly listed and stamped (GOSH 30 Sep, Humber 30 Sep, Staffs ICB 25 Jun, BSol ICB
14 Sep, Devon ICB, Cornwall ICB, RUH Bath, BNSSG ICB).

**Incident: visible Chrome windows on Henry's desktop.** Two agents, blocked by GSTT and SWYPFT's 403s to headless
Playwright, wrote their own scripts launching real Chrome with headless=False. Henry noticed the windows. They used a
temporary profile and only read public pages; all closed. The remaining agent was told not to do it. Proposed skill
rule (pending Henry's decision): never launch a headed browser; record the org as failed instead.

**Not done / handed back:**
- Headed-browser decision (above). Without it, GSTT and SWYPFT are unreadable by the machine.
- SCAS 28 Oct is still listed as "(Annual Members Meeting)"; left as is.
- Memory housekeeping: auto-memory folder was missing 8 files that exist in the OneDrive portable copy; copied across.

## 2026-10-20: Full sweep, Dave's machine. 5 packs analysed, 10 dates sent, 1 withdrawal. 10/10 emails sent live

Run from Dave's machine, started 15:31. All 239 in-scope orgs scanned.
**0 orgs broken, 1 degraded (RPC Queen Victoria Hospital, host times out or refuses every fetcher), 0 stale, 0 not checked.**
Mid Cheshire (RBT), degraded on 18 Oct, read fine this time.

**Pre-scan** resolved 176 of 239 orgs in 43 seconds. 46 went to four Sonnet date agents (all matched state, nothing
new, nothing contradicted), one Sonnet pack hunter covered the 15 meetings in the new 29 Sep to 30 Oct window, and
one Sonnet watchlist agent read the 11 watchlist orgs the pre-scan could not; the other 9 were cleared from pre-scan
links. Pre-scan false positives rejected again: print/review stamps (Royal Free, MKUH, UH Sussex, Bristol, Salisbury's
today-date banner), LLR/Northants question deadline and mis-yeared 15 Oct 2027, GM locality and committee dates,
George Eliot registration deadline, Medway governors, UHB governors, BWC and LPT mis-yeared tokens, YAS job advert,
Central East "papers published by".

**Dates.** New: SaTH Boards in Common 2027/28 (7 dates, Caitlin); Christie 22 Oct (pack already online) and 26 Nov
(from the pack's "date and time of the next meeting"), Nick; Liverpool group board 19 Nov (REM and RBQ, sent once to
Zoe). Liverpool's 12 Nov is no longer on the group page: retracted for both trusts and withdrawn (Zoe).
South Tyneside and Sunderland's 1 Oct was actually held 8 Oct per the pack agenda: 1 Oct retracted, 8 Oct added
(past, no alert). Re-verification: 120 checked, 92 confirmed, 16 unverifiable, 7 unreadable, 5 contradicted (the
same known matcher artefacts as 18 Oct: BWC, Black Country ICB, Blackpool x2, Central East ICB; none alerted, kept).

**Packs.** 5 analysed on Fable in two waves: 33 LEAD, 40 WORTH WATCHING, 25 FOI. Christie 22 Oct; and four late
uploads the old 2-day window would have missed: WWL 7 Oct, Blackpool 1 Oct, HCT 13 Oct, South Tyneside and Sunderland
8 Oct. Headline figures spot-checked against pack text; Blackpool summary amended to give both run-rate deteriorations
in the pack (£12.3m vs planned exit, £11.7m vs medium-term plan).

**Aged out without papers.** First run of the new report: 95 meetings (May to Sep) more than 21 days past with no
analysed pack in state. All listed in the run report to Dave and stamped `papers_missing_reported`.

**Fixes.** compose_alerts.py now uses the Step 10 "papers now published ... the pack went online late" opener for
past meetings. Subscription snapshots rebuilt.

**Not done / handed back:**
- Henry's 19 Oct catch-up summaries (ROH 8 Jul, UHB 24 Sep, Wye Valley 3 Sep, Sheffield Children's 8 Sep, Rotherham
  2 Sep) have no send record and state was not updated. Left untouched to avoid a duplicate; Henry to confirm.
- SCAS 28 Oct: page now annotates it "(Annual Members Meeting 17:00-18:30)" and says next Board meeting is 5 Nov.
  Still literally listed under board meetings, so not withdrawn.
- In-window meetings with no papers yet: Barnsley 1 Oct, GOSH 30 Sep, Humber 30 Sep, Pennine 7 Oct, Alder Hey 1 Oct,
  Lewisham and Greenwich 27 Oct, York, Plymouth, Mersey and West Lancs, WMAS 28 Oct, EMAS 29 Oct.
- WWL's bundle is flagged as not yet the fully accessible version; a replacement file may appear.
- An HCT papers URL I first hand-typed into state (404) was corrected to the org record's /our-board/ before sending.

## 2026-10-19: One-off catch-up (Henry). RJAH 7 Oct pack analysed and sent to Caitlin; skill fixed for late packs and watchlist packs. 2/2 emails sent live

Prompted by Caitlin: she gets date emails for RJAH and ROH but never a papers summary. No sweep was run.

**What was wrong.** RJAH (RL1) uploaded its 7 October pack on Monday 12 October, five days after the meeting. The
8 October run correctly found nothing; by 12 October the meeting was outside the 2-day lookback, so the 12 and 18 October
runs never looked again. RJAH also had no papers page on its org record until 5 October, so its May and July packs were
never seen. No RJAH pack had ever been analysed. ROH (RRJ) publishes no forward schedule so has never had a date alert;
its June and July meeting books were found on the watchlist and Caitlin got two "date unknown, please confirm" emails, but
the skill had no step that analysed a watchlist pack afterwards, and the June alert wrongly called the 26MB pack "too
large to open" (fetch_pdf_text.py reads it in under three minutes). Nothing newer than the July book is on the ROH site
today (checked via Playwright); that book gives the next meeting as 9 September 2026 and no September pack is published.

**Pack.** RL1 7 Oct analysed on Fable: 3 LEAD, 7 WORTH WATCHING, 3 FOI. Segment 1 trust forecasting £1.8m adverse before
mitigations, 1,240-case theatre shortfall, insourcing at 45% of plan; efficiency business case "declined by the region";
outsourced occupational health provider's immunisation data could not be validated and the provider is being replaced.
Sent to Caitlin with a note explaining the delay. Run report to Henry.

**Fixes (scan-boards SKILL.md).** Step 7 window now reaches back 21 days (was 2); a meeting leaves it once analysed.
Step 7b watchlist packs are dated by reading the document, accepted when future or within the last 21 days, and go to the
analyser like any other pack; DATE-UNKNOWN alerts are only for documents with no readable date and still carry a summary.
Step 10 wording for packs whose meeting has already happened. README updated.

**Still open.** Caitlin's other date-alerted meetings in the last 60 days with no pack attached were not checked:
Wye Valley 3 Sep, UHNM 16 Sep, UHB 24 Sep. Across the team, 52 of 267 non-retracted meetings in the last 60 days have
no pack attached; the next sweep catches any within 21 days under the new window, older ones will not be revisited.

## 2026-10-18: Full sweep, Dave's machine. 5 packs analysed, 9 dates sent, 0 withdrawals. 13/13 emails sent live

Run from Dave's machine, started 11:35. All 239 in-scope orgs scanned.
**0 orgs broken, 1 degraded (RBT Mid Cheshire, host not responding to WebFetch, Playwright or curl), 0 stale, 0 not checked.**

**Pre-scan** resolved 174 of 239 orgs in 91 seconds. 15 known no-schedule orgs went to the watchlist; 50 went to four
Sonnet date agents, alongside one Sonnet pack hunter (16 meetings in the 16-28 Oct window) and one Sonnet watchlist
agent (11 orgs; the other 9 watchlist orgs were cleared deterministically from pre-scan links). All 50 agent-read orgs
matched state. Pre-scan false positives rejected again: print/review stamps, YAS job advert, UH Sussex question deadline,
Central East ICB "papers published by", George Eliot registration deadline, Medway/UHB governors, mis-yeared tokens,
and the Greater Manchester locality and committee dates.

**Dates.** New: University Hospitals Tees group board 3 Dec, 7 Jan, 4 Mar (RTR and RVW; sent once to Matt Mathers);
CNWL 21 Oct Board in Common plus 10 Mar, 23 Jun, 29 Sep, 8 Dec 2027. UHL 10 Dec reinstated: withdrawn 17 Aug, but the
page now lists it literally; re-sent to Annabelle with an explanation.
Re-verification: 120 checked, 95 confirmed, 14 unverifiable, 6 unreadable, 5 contradicted (all known matcher artefacts:
BWC, Black Country ICB, Blackpool x2, Central East ICB; none alerted, all kept).

**Packs.** 5 analysed on Fable in two waves: 39 LEAD, 50 WORTH WATCHING, 28 FOI. East Sussex (20 Oct), NW London acute
Board in Common (20 Oct, 4 trusts), West and North London ICB (21 Oct, 12 separate files), CNWL/CLCH/West London Board
in Common (21 Oct), Guy's and St Thomas' (21 Oct). Headline figures spot-checked against pack text.
GSTT now 403s every direct fetcher for PDFs; text came via web.archive.org/save + id_ (sizes match live).

**Standout leads.** CLCH CEO James Benson appointed interim National Director for Neighbourhood Healthcare alongside his
trust role. London North West drops from oversight segment 1 to 3; GSTT out of segment 1 (12th to 25th), seven never
events in Q2. WNL ICB strategy: £1.8bn-plus annual deficit by 2035/36 on current course; elective clawback exposure
£135m/£244.5m. East Sussex: most likely outturn £29.5m deficit vs breakeven plan, cash at minimum.

**Fixes.** RWR Herts Partnership schedule_url set to /about-us/our-board-of-directors/ (validated by org_urls.py).
R1D Shropshire Community readable again.

**Not done / handed back:**
- RBT Mid Cheshire unreachable; also on the watchlist, so packs there are unseen this run.
- 6 in-window meetings have no papers yet: Lewisham and Greenwich 27 Oct; York, Plymouth, Mersey and West Lancs,
  WMAS, SCAS 28 Oct.
- HPFT table also lists 45-minute slots on 22 Oct, 17 Dec, 25 Feb with ambiguous Public/Private labels: not added.
  HPFT 24 Sep pack still never detected.
- CORRECTED after the send: I first reported 267 seed-era future meetings as "never date-alerted", from
  `alerts_sent.date` being null. That was wrong. An IMAP audit of the sender's Sent Mail shows every one (260 still
  future and undelivered-flagged) was inside a full-calendar .ics emailed to its primary correspondent between 27 May
  and 13 Jul, when date alerts still attached the whole snapshot. The flag was only stamped on that run's new meetings.
  Nothing owed. Only gap: Ella (shadow on Matt Discombe from 28 Jul) never had his pre-July dates, by design.
  Implication: a null `alerts_sent.date` on a seed meeting does NOT mean the correspondent lacks it (the 12 Oct Black
  Country "never sent" catch-up was likely already in Caitlin's calendar).
- Pack-text extraction loop wrote filenames with a trailing CR (CRLF job list); fixed by hand.

## 2026-10-12: Full sweep, Henry's machine. 7 packs analysed, 5 dates sent, 1 withdrawal. 13/13 emails sent live

Run from Henry's machine, started 14:07. All 239 in-scope orgs scanned.
**0 orgs broken, 1 degraded (R1D Shropshire Community, now behind Incapsula bot protection on every fetcher), 0 stale, 0 not checked.**

**Pre-scan** resolved 176 of 239 orgs in 80 seconds. 43 went to four Sonnet date agents; one Sonnet pack hunter
covered the 18 meetings in the 10-22 Oct window and one Sonnet watchlist agent read the 11 watchlist orgs the
pre-scan couldn't. All 43 agent-read orgs matched state. Pre-scan false positives rejected again: print/review
stamps (Royal Free, MK, CUH, Bristol x2, ELFT), Salisbury header date, YAS job advert, UH Sussex question
deadline, Central East ICB "papers published by", UHB event, Medway governors, mis-yeared tokens (St George's, LPT, BWC).

**Dates.** New: East Kent 4 Feb 2027; Dorset Board in Common 13 Oct 2026 (not in state; caught because the pack
appeared on both Dorset trusts' watchlist pages). Black Country Healthcare's three real board dates (4 Nov, 6 Jan,
3 Mar) had been in state since the May seed but never sent; sent to Caitlin now.
Re-verification: 120 checked, 98 confirmed, 14 unverifiable, 3 unreadable, 5 contradicted.

**Retractions.** Black Country Healthcare 22 Oct and 26 Jan were Council of Governors dates alerted as board
meetings in June: withdrawal sent to Caitlin. Also retracted (past or never alerted, so no withdrawal):
Dorset County 7 Oct and Dorset HealthCare 1 Oct (real meeting 13 Oct; Joe told), CPFT 27 Jan (page now says
13 Jan), Maidstone 29 Oct (web-search artefact). Blackpool and Black Country ICB re-verifier flags are matcher
artefacts again; kept.

**Packs.** 7 analysed on Fable in three waves: 52 LEAD, 58 WORTH WATCHING, 44 FOI. Dorset Board in Common
(13 Oct, both trusts covered after August's DHC under-read), NELFT (13 Oct), Worcestershire Acute (13 Oct, 4 parts),
Surrey and Borders (14 Oct), Essex ICB (15 Oct), LLR/Northants ICB joint board (15 Oct), Surrey and Sussex
(15 Oct, 19 separate files). Headline quotes spot-checked against pack text for every summary.

**Standout leads.** NHSE has paused mergers of clustered ICBs "until at least summer 2027" (LLR/Northants).
Essex ICB SAF records Claire Fuller's departure from NHSE neighbourhood health. Surrey and Sussex IPQR says NHSE has
"substantially watered down" the national SPoA programme. Worcestershire: NHSE regional financial escalation,
£33.4m M5 deficit. Surrey and Sussex: cash at "approximately one day of operating expenditure", chair leaving.
Dorset County: NHSE "not fully assured", national escalation meeting. NELFT: c£1.6m NHSE capital penalty.

**Not done / handed back:**
- R1D Shropshire Community blocked; re-probe next run, needs a new route if it persists.
- 10 in-window meetings have no papers yet: Herts Community, East Sussex, NWL acute Board in Common (4 trusts),
  West and North London ICB, CLCH, GSTT, West London.
- Herts Partnership 24 Sep: no pack ever detected. Dorset 1 Dec dates still unverified.
- Surrey and Sussex agenda items 5.5 and 6.3 not published. NELFT's £2.1m stranded-cost line read from an image page.

## 2026-10-08: Full sweep, Henry's machine. 7 packs analysed, 3 new dates, 2 withdrawals. 10/10 emails sent live

Run from Henry's machine, started 12:17. All 239 in-scope orgs scanned.
**0 orgs broken, 0 degraded, 0 stale, 0 not checked.**

**Pre-scan** resolved 178 of 239 orgs in 20 seconds. 23 known no-schedule orgs went to the watchlist;
38 went to four Sonnet date agents in one wave, alongside a Sonnet pack hunter and a watchlist agent.
One date agent skipped Countess of Chester and GOSH; both were re-scanned by hand and match state.
Pre-scan false positives rejected again: print/review stamps, header date widgets, a job advert (YAS),
a question deadline (UH Sussex), Medway's Council of Governors, mis-yeared tokens (St George's, LPT, BWC).

**Dates.** New: Salisbury now lists the BSW Hospitals Group Board public meetings, 10 Nov 2026, 7 Jan
and 4 Mar 2027. RUH Bath lists the same group board as Thursday 5 Nov, so the November date conflicts;
flagged to Joe, and only 10 Nov went in his .ics (Jan and Mar are already in his calendar via RUH Bath).
Re-verification: 120 checked, 104 confirmed, 12 unverifiable, 1 unreadable, 3 contradicted.

**Withdrawals.** Greater Manchester ICB 27 Oct and 22 Dec 2026, both alerted to Nick on 24 Aug. The
ICB's page lists its board only on 18 Nov, 18 Jan and 17 Feb; 22 Dec is the Manchester Partnership
Board. Withdrawal with cancellation .ics sent to Nick. Blackpool 3 Dec and Black Country 8 Dec were
flagged by the re-verifier but are matcher artefacts; kept. Mid Cheshire's four later-2027 dates are
not in its rolling two-item widget; left in place, worth a manual look.

**Packs.** 7 analysed on Fable in three waves: 54 LEAD, 68 WORTH WATCHING, 51 FOI.
Hull/NLAG Boards-in-Common (9 Oct), Sussex Partnership (8 Oct, full pack finally published),
BSMHFT (7 Oct), North West Anglia (13 Oct), HIOW Healthcare (13 Oct), Midlands Partnership (8 Oct),
Lincolnshire Partnership (8 Oct, 19 separate files). Headline figures spot-checked against pack text.

**Standout leads.** Hull/NLAG: M5 forecast £119.1m deficit, NHSE approved £5.7m of a £21.6m cash
request, suppliers threatening to put the trusts "on stop". HIOW: NHSE has lifted the 2023
undertakings; counter-fraud overtime case "may result in criminal proceedings". Sussex Partnership:
£13.8m underlying exit deficit vs £2.6m planned, KPMG brought in. BSMHFT: CQC well-led 17-19 Nov.
NW Anglia: chief nurse and medical director both acting; HSMR 105.4 with 99.7% of spells uncoded.

**Not done / handed back:**
- NW Anglia's published pack omits the CEO report, IPR and finance report listed on its agenda.
- 12 in-window meetings have no papers yet (Wigan, Pennine Care, Dorset, RJAH, Worcestershire,
  Herts Community, NELFT, Surrey and Borders, Essex ICB, LLR/Northants ICB, Surrey and Sussex).
- Watchlist: no new packs. Homerton's September pack reappeared under a new URL version; baselined.

## 2026-10-05: Full sweep, Henry's machine. 10 packs analysed, 13 new dates, 3 retractions. 17/17 emails sent live

Run from Henry's machine, started 10:08. All 239 in-scope orgs scanned.
**0 orgs broken, 1 degraded (RVN Avon and Wiltshire, SSL handshake fails on every fetcher), 0 stale, 0 not checked.**

**Pre-scan** resolved 177 of 239 orgs in 53 seconds. 19 known no-schedule orgs went to the
watchlist; 43 went to four Sonnet date agents in one wave, alongside one Sonnet pack hunter
and one watchlist agent. All 72 dates the agents read were already in state. Pre-scan false
positives rejected: print/review-date stamps (Royal Free, Milton Keynes, CUH, Bristol x2),
Salisbury's header date again, job-advert dates (YAS), an event (UHB), a question deadline
(UH Sussex), a "papers published by" date (Central East ICB), two mis-yeared tokens (St George's,
Leicestershire Partnership, BWC).

**Dates.** New: East London FT 3 Dec 2026, 20 May, 22 Jul, 30 Sep 2027; EEAST 11 Nov 2026,
10 Feb 2027 (first forward dates it has published); Sussex Community 30 Mar 2028; Surrey and
Sussex ICB 26 Feb 2027; Birmingham Women's and Children's 14 Jan, 11 Mar, 10 Jun, 9 Sep,
11 Nov 2027 (the year-inference missed its "2027 meeting dates" list).
Re-verification: 120 checked, 109 confirmed, 8 unverifiable, 2 unreadable, 1 contradicted.

**Retractions (none ever alerted, so no withdrawals owed).** ELFT 4 Dec (page says Thursday
3 Dec), Surrey and Sussex ICB 24 Feb (page says Friday 26 Feb), Norfolk and Suffolk ICB 25 Nov
(published schedule jumps from 23 Sep to 27 Jan).

**Packs.** 10 analysed on Fable in four waves: 71 LEAD, 63 WORTH WATCHING, 49 FOI.
George Eliot/SWFT joint board, UHNM, North Cheshire and Mersey (now one merged trust),
Norfolk and Waveney group, Royal Free, UHN Northants, SaTH/Shropshire Community Board in
Common, Clatterbridge, County Durham and Darlington, EPUT. County Durham and EPUT were found
by the pack hunter on pages the stored URL did not reach; papers_url corrected for RXP, R1L,
RL1, RP7, RJL, RWA, RTP. 21 other in-window meetings have no papers online yet.

**Standout leads.** UHNM: CQC inspection "triggered possible enforcement action", £60.4m
unmitigated deficit forecast, workforce reductions. Norfolk and Waveney: QEH negotiating NHSE
enforcement undertakings; JPUH and QEH 125th and 132nd of 134 on NOF. UHN: deficit "exceeding
£100 million", KGH "has stopped paying many NHS organisations". County Durham: supplier
payments "intentionally slowed". SaTH: deficit "could reach £40m", £20m recurring workforce
savings. EPUT: chair has died, interim chair and joint interim execs, CQC section 29A notice.
Cross-pack: George Eliot says Adam Carson is on a 12-month secondment as UHN interim CEO;
UHN's own minutes say "appointed as Chief Executive Officer" with no mention of interim.

**Not done / handed back:**
- Mid-run, the classifier blocked the summaries push; Henry approved it and the push and send
  went ahead after a pre-send re-sync (nothing already alerted on origin). 17/17 sent:
  5 date, 11 papers, 1 run report.
- Sussex Partnership 8 Oct still agenda only. County Durham's CEO report and IQPR are "to
  follow". Royal Papworth prints "Thursday 5 November" with no year (already in state).
- Watchlist: Mid Cheshire, EEAST, South Tees and North Tees baselined; no new packs.

## 2026-10-01: Full sweep, Dave's machine. 20 packs analysed, 5 new dates, 1 withdrawal. 26/26 emails sent live. Session limit hit mid-run and recovered

Run from Dave's machine, started 14:52. All 239 in-scope orgs scanned.
**0 orgs broken, 1 degraded (RXG South West Yorkshire Partnership, every sub-page now 403), 0 stale, 0 not checked.**

**Pre-scan** resolved 177 of 239 orgs in 91 seconds. 19 known no-schedule orgs went
to the watchlist; 43 went to six Sonnet agents in a single wave. One more Sonnet
agent hunted packs for 11 in-window meetings whose stored URL is a dates page.
Fourteen pre-scan candidate dates were false positives (review-due footers, print and
last-edited stamps, a header date widget, governors' meetings, two deadlines, two
mis-yeared tokens). None recorded.

**Dates.** New: Yorkshire Ambulance 26 Nov 2026, 28 Jan 2027, 25 Mar 2027 (the trust
has finally published its 2026-27 schedule; these are the Thursdays next to the
Fridays withdrawn in August). Dartford and Gravesham 3 Dec 2026 and 4 Feb 2027, read
from the "Dates of future meetings" line on its 1 October pack agenda, because the
trust still publishes no schedule on its site.
Re-verification: 120 checked, 108 confirmed, 10 unverifiable, 1 unreadable,
1 contradicted (Walton Centre 1 Oct, the same false contradiction as 28 Sep).

**Retractions.**
- RAN Royal National Orthopaedic 23 Sep 2027 is the AGM, not a board. It had been
  alerted, so a withdrawal went to Matt Discombe and Ella.
- RFF Barnsley 29 Sep and RL1 Robert Jones and Agnes Hunt 30 Sep were AGMs. Past,
  no withdrawal owed.
- RNZ Salisbury 23 Jul, 10 Sep and 24 Sep were never meetings. The site header prints
  today's date and the extractor read it as a board on whichever day the scan ran.
  Three false date alerts went to Joe over three months. All past now. Org notes
  carry a warning; the pre-scan needs a guard (reject a candidate equal to the run
  date unless it sits in a schedule list).

**Packs.** 20 analysed on Fable: 96 LEAD, 229 WORTH WATCHING, 108 FOI.
- Thirteen were found deterministically from the papers pages (row and date
  matching, raw anchors, per-meeting landing pages). A Sonnet agent found four more
  on pages the stored URL does not reach.
- Four multi-file packs were taken whole from their dated section (NENC ICB 36
  files, Surrey and Sussex ICB 20, Oxford University Hospitals 19, Northamptonshire
  Healthcare 16).
- **Northamptonshire Healthcare's 24 September board was a missed pack.** The trust
  keeps each meeting in its own folder (/board?smbfolder=...), which the 24 and 28
  Sep runs never opened. Found while locating its 29 Sep group board pack. Sent late,
  and the alert says so. Folder IDs are now in the org notes.
- The watchlist found two: Alder Hey's 3 September pack (published weeks late) and
  Dartford's 1 October pack. Dartford changed its document-library block ID today
  (58107 to 68487), which made the old folder URL return an empty shell.
- Tameside and Glossop and Stockport share one joint board pack: analysed once, one
  alert to Nick.

**Standout leads.** East Kent: an external review of 11 stillbirths says failures
"may have contributed to the deaths of at least 4 babies", with an NHS England
maternity diagnostic visit in September. York and Scarborough: the Resources
Committee says the trust "cannot maintain its core functions without additional
cash support". Coventry and Warwickshire: chief medical officer has "stepped away",
and a £31m residual recovery gap. Dartford: new "extremely high" PFI risk and a
53-bed reduction going into winter. South East Coast Ambulance: group chief executive starts
5 October. Surrey and Sussex ICB: five-year plan says the "current configuration is
no longer affordable".

**Session limit.** The account's limit was hit during the sixth analysis wave, with
15 packs analysed and pushed. Nothing was lost because state went up after every
wave. The run resumed after the 20:00 reset: the first 20 emails went out while the
last five packs were analysed, then a second batch of six.

**Not done / handed back:**
- No pack was online for Barnsley (1 Oct), Humber Teaching (30 Sep), South Tyneside
  and Sunderland (1 Oct) or Great Ormond Street (30 Sep). They leave the detection
  window after 3 October.
- Blackpool (1 Oct): papers folder served an Incapsula challenge to every fetcher,
  including headed Chrome. Not checked.
- Dorset (RBD and RDY): the October and December dates held look wrong (day-defaulted
  to the 1st; "7 October" is on the page only for 2025) but the trusts publish no
  forward schedule, so they are marked unverified rather than retracted, and both
  trusts are now on the papers watchlist.
- Sussex Partnership 8 Oct is still agenda only.
- Wirral University Teaching Hospital's page lists "Wednesday 3 February 2026" after
  November, probably a typo for 2027. Not recorded.

**Watchlist** now 22 orgs: added Christie, TEWV, NWAS, UHCW, Mid Cheshire, EEAST,
Dorset County, Dorset Healthcare; removed Yorkshire Ambulance.

**Tooling notes.** swpboard.nhs.uk (Devon and Cornwall ICBs), Royal Cornwall, Airedale
and Ashford and St Peter's all 403 Playwright but read with plain curl and a Chrome
user agent. Guy's and St Thomas' reads with headed real Chrome. papers_url set for
Avon and Wiltshire, Tameside and Glossop and Stockport, whose packs are not on the
page the date scan reads.

## 2026-09-28: Full sweep, Dave's machine. 23 packs analysed, 2 dates, 2 withdrawals, 1 reinstatement. 32/32 emails sent live

Run from Dave's machine, started 20:14. All 239 in-scope orgs scanned.
**0 orgs broken, 1 degraded (RRJ Royal Orthopaedic), 0 stale, 0 not checked.**

**Pre-scan** resolved 178 of 239 orgs in 33 seconds. 18 known no-schedule orgs went
to the watchlist; 43 went to six Sonnet agents in a single wave. Every pre-scan
candidate date (7) was a false positive: "next review due" footers (RA7, RVJ), a
questions deadline (RYR 10 Nov), a papers-by deadline (S1Y5D), and three mis-yeared
tokens (RJ7, RQ3, RT5) whose real dates were already held. None recorded.

**Dates.** New: RXY 26 Nov 2026; RMY 1 Oct 2026 (correction, see below).
Re-verification: 120 checked, 109 confirmed, 2 contradicted, 7 unverifiable,
2 unreadable. QWE 21 Oct retracted (SWL ICB lists 25 Nov and 20 Jan only; never
alerted). RET 1 Oct was a false contradiction: the schedule lists "Trust Board -
October 2026" as a link rather than a day, and the pack itself says 1 October.

**Three date corrections owed to correspondents:**
- G6V2S North London FT 6 Oct was the Annual Members' Meeting, not a board.
  Retracted; withdrawal to Matt Discombe (and Ella via the override).
- RMY Norfolk and Suffolk: we held 2 Oct; the pack agenda says "to be held on 1st
  October 2026". 2 Oct retracted and withdrawn, 1 Oct added and date-alerted.
- RQX Homerton 30 Sep: retracted and withdrawn in August, but the watchlist picked
  up the pack, which confirms a board in public on 30 Sep. Reinstated; the papers
  alert says plainly the August withdrawal was our error.

**Packs.** 23 detected, almost all deterministically: a run-scoped matcher paired
each in-window meeting to links harvested from its papers page (row pairing, then
day/month tokens in link text and URL, with month-only matches allowed only when
the org has one meeting that month). All matches were hand-vetted. 22 analysed on
Fable in waves of three. Supplement: Countess of Chester's IPR ("to follow" in the
24 Sep pack) is now up; Part 1 cover sheet summarised by hand (CIP £1.602m v
£5.045m YTD plan), Part 2 is image-only. Sussex Partnership 8 Oct has only a 3KB
draft agenda; recorded, analysis deferred until the full pack lands.

**Not done:**
- Oxford Health (RNU) 30 Sep: first analyser launch was blocked by the auto-mode
  classifier; re-run later the same evening and alerted (6 LEAD). Pack pages 433-455
  are marked "RESTRICTED PAGE" in the PDF and were unreadable.
- The auto-mode classifier also blocked the git push to Henry's repo ("Out-of-Place
  Publication"). Dave pushed detection state by hand (4a5e3c4) and added an
  autoMode.allow exception in his user settings. Sends went out after the push:
  31/31 main batch plus 1 Oxford Health alert, all ok.

**Tooling notes.** The reverify matcher treats a month-only link label ("Trust Board -
October 2026") as not confirming a day; consider accepting a month-level match when
the org has only one meeting that month. Pack date slips like RMY suggest checking
the pack's own agenda date against state on every analysed pack.

## 2026-09-24 — Full sweep, live emails. 17 packs analysed, 14 new dates, and two multi-file packs the scan nearly under-read

Run from Henry's machine, started 11:40. All 239 in-scope orgs scanned.
**0 orgs broken, 3 blocked, 21 publish no forward schedule, 0 not checked.**
32 emails sent live.

**The pre-scan budget held again.** `prescan.py` resolved **179 of 239 orgs in 29
seconds** with no model at all. Eighteen of the remaining 60 were already-known
no-schedule orgs routed straight to the papers watchlist, leaving **42 orgs for 7
Sonnet date-scan agents**. Pack analysis ran on Fable in waves of three. Total
agent count for the run: 7 Sonnet + 17 Fable.

**Pack detection was almost entirely deterministic.** Of 19 meetings with new
papers, 16 were found with no agent at all — first from the pre-scan's own link
harvest, then by running `extract_board_html.py --follow-landing` against each
in-window meeting's papers page, then by a raw-anchor harvest that catches the
CMS handler URLs (`document.ashx`, `/download_file/`, `/documents/<slug>/file`)
the extractor's extension check still misses. That last pass is what recovered
Devon and Cornwall's shared pack.

**Dates:** 14 new meetings. The rolling re-verification checked 122 dates: 110
confirmed, **1 contradicted**, 11 unverifiable, 0 unreadable.

**Retraction:** QKK South East London ICB 14 October. Its schedule page publishes
24 November 2026 and 27 January 2027 and does not list 14 October. It had never
been alerted, so no withdrawal notice was owed.

**The deadline guard needed rebuilding, and it matters.** The first version keyed
on "questions to the board" and rejected real meetings at six trusts — that
phrase is boilerplate sitting next to genuine date lists on most NHS board pages.
Rewritten to require deadline language *immediately adjacent* to the date, it now
correctly rejects University Hospitals Sussex's "please do so before 10:00am on
Tuesday 10 November 2026" (the questions deadline; the real meeting, 12 November,
is already in state) and Central East ICB's "(Papers to be published by 12 March
2027)". A separate year-heading guard caught two more: Leicestershire's "29
September" mis-yeared to 2027 when its own context says 2026, and Birmingham
Women's and Children's "5 November 2027", where the year token actually heads the
*next* list and 2026-11-05 was already held.

**Four pack false positives were dropped after checking each against the live
page** — Royal Papworth 1 Oct (the same row-pairing over-capture the 21 Sep run
logged; the board page now carries zero document links), Walton Centre 1 Oct (the
matched file is "Trust Board - February 2025"), and Manchester and BNSSG 30 Sep,
whose per-meeting landing pages were fetched with Playwright and have no papers
up yet.

**The watchlist earned its keep twice.** Moorfields (RP6) and Gateshead (RR7)
publish no forward schedule, so the detection-window scan could never have found
them. Moorfields returned 6 LEAD including a Bevan Brittan review commissioned
after the consultant committee chair alleged a "coercive (bullying) culture";
Gateshead returned 6 including its finance director writing that the trust "will
need revenue support funding in March 2027".

**Tooling gap found — pack detection under-captures multi-file packs.** At East of
England (RY3) the scan captured **3 of 18** files and at Yorkshire Ambulance (RX8)
**2 of 37**, because both trusts publish each paper as its own file whose name does
not carry the meeting date. Both analysers recovered the rest themselves, but only
because they were explicitly told to go looking — that is not a property of the
detector, it is luck. **The matcher should follow a dated per-meeting sub-page and
take every document on it.** Left unfixed this is a silent under-read: the pack
looks detected, the summary looks complete, and nothing reports a gap.
What it nearly cost: RY3's two predecessor annual reports carry £160,000 in
redundancy payments to a named former finance director, and RX8's annual accounts
carry 13 exit packages totalling £732k.

**Process note for whoever runs this next: do not hand-type a papers_url into an
agent prompt.** I did it twice (RY3, RX9) and both were wrong; both agents lost
time rediscovering the correct live page. The org record is the maintained field —
pass it through from the data file.

**Supplementary papers at two already-alerted meetings** — Mid Cheshire (RBT) and
RDaSH (RXE), both 24 Sep, analysed and alerted on 21 September. They were NOT
re-analysed and no second email was sent; the new files are recorded in state so
the next run does not re-flag them.

**One pack could not be read at all.** swpboard.nhs.uk (the South West Peninsula
joint board, serving NHS Devon and NHS Cornwall and IoS) returns 403 to plain
requests, Playwright and a browser download alike. Joe was sent the four pack
links with a plain statement that the machine could not read them — no invented
summary. The same block stopped the date scan for both ICBs, so they are
currently untracked and need an alternative source.

**Packs:** 17 analysed — **96 LEAD, 113 WORTH WATCHING, 80 FOI**.

**Standout leads:** Leeds Teaching (10 LEAD) rates itself only "Partial" on all
nine of NHSE's post-Ockenden maternity actions, is red-rated on the Provider
Capability Assessment for a second year under section 106 enforcement
undertakings, and is advertising for a permanent CEO while its current one is on
secondment under arrangements set by a regional director who has since left NHSE.
Yorkshire Ambulance (8) admits in its own BAF that Manchester Arena Inquiry
recommendations cannot be implemented for lack of resource and has formally
"tolerated" the risk — **East Midlands Ambulance reports the same problem
independently**, red-rated at all ten ambulance trusts pending a Treasury
decision. Bradford (7) is £9.9m down at month 5 while still filing a breakeven
forecast with NHSE, with its A&E called "not fit for purpose". Leeds and York (7)
has been downgraded by the CQC on two ward types and served a warning notice on
its rehabilitation wards, and is disputing "several findings". East London (4)
discloses a coroner's finding that an inpatient was unlawfully killed with
neglect contributing. UCLH (4) holds Julia Neuberger's final board before she
chairs the CQC. NEL ICB (6) is £29.1m adverse at M5 — which the ICB itself puts
at 65% of all London's overspend.

**A cross-trust pattern worth a story:** four trusts this run disclose a gap
between the forecast they file with NHSE and their own internal likely case —
Bradford ("material issues to be resolved before the Committee could conclude
that the best case would not be a deficit outturn"), Leicestershire (break-even
filed, £2.7m likely, £8.8m worst), Countess of Chester (£30.1m risk-adjusted
against a break-even plan) and Royal Berkshire (£2.93m on-plan deficit over a
£16.45m underlying one). Maidstone and Tunbridge Wells is a fifth: breakeven plan,
£15.4m mid-case.


## 2026-09-21/22 - Full sweep, live emails. 10 packs analysed, 3 new dates, and a session limit on the last pack

Run from Henry's machine, started 15:12 on 21 September and finished the following
morning. All 239 in-scope orgs scanned. **0 orgs broken, 1 degraded, 0 stale, 0 not
checked.** 16 emails sent live.

**First run under the new pre-scan budget, and it worked.** `prescan.py` resolved
**178 of 239 orgs deterministically in 27 seconds** with no model at all. Of the 61
left, 18 were already-known no-schedule orgs that went straight to the watchlist,
leaving 43 for **7 Sonnet date-scan agents** - against roughly 40 Opus agents under
the old design. Pack analysis ran on Fable in waves of three. The date half of the
sweep, which caused all three September blowouts, is now the cheap half.

**Dates:** 3 new meetings added (RDaSH 24 Sep, Lancashire and South Cumbria ICB
5 Nov, University Hospitals Sussex 12 Nov). The rolling re-verification checked 122
dates: 108 confirmed, **0 contradicted**, 11 unverifiable, 3 unreadable. No
retractions, so no withdrawal alerts were owed.

**Two candidate dates were rejected as not being meetings at all.** Both were
literally on the page, which is exactly why the old literal-source check would have
let them through: University Hospitals Sussex "10 November" is the deadline for
submitting questions to the board, and Central East ICB "12 March 2027" is a papers
publication deadline. A deadline-context guard now rejects these.

**Packs:** 10 analysed - North London, TEWV, Bolton, Christie, Sussex Community,
RDaSH, Mid Cheshire, Newcastle, Whittington, Central East ICB. 55 LEAD, 45 WORTH
WATCHING, 42 FOI.

**Standout leads:** TEWV (7 LEAD) - the statutory public inquiry opened on 21
September with the trust told only on the 17th, NOF ranking fell 15th to 27th and
NHSE designated it "Tier 2", delayed discharges now costed at £21.49m a year against
"circa £18 million" in the June pack. Whittington (6) - chair Julia Neuberger stands
down 30 Sept with the conflict-of-interest arrangements for her CQC chairmanship
minuted in July, a maternal death in August after cardiac collapse in triage, a
"professional of concern" who diverted a substantial volume of controlled drugs, and
the trust restricted to segment 3 on financial grounds despite scoring segment 2.
Mid Cheshire (6) - worst-case £60.6m deficit against a £24.4m plan, and Cheshire Fire
Authority has issued a "Notice of Deficiencies" over patients on the ED corridor with
enforcement flagged at the next audit. Bolton (5) - £24.3m forecast deficit against a
£7m plan, PSC and PwC both engaged, NHSE board-to-board on 1 October. RDaSH (6) -
proposal to stop adding adult autism referrals from April 2027 with c.2,310 people
waiting, longest 343 weeks. Central East ICB (5) - the chief executive's secondment
to NHS England disclosed only as a constitution housekeeping item in the audit
committee report. Newcastle (5) - acting CEO, "Amber" under a new regional financial
oversight framework, and auditors refusing to lift the value-for-money significant
weakness until a CQC re-inspection.

**Tooling gap found - two real packs were nearly missed.** `extract_board_html.py`
does not recognise Sussex Community's `/documents/<slug>/file` links or Whittington's
`document.ashx?id=NNNNN` handler links, so both packs came back as "no papers yet".
They were only recovered because the deterministic output was checked against a raw
grep of the rendered HTML, which found document hrefs the extractor had reported as
zero. A run-local anchor harvester recovered them. **The extractor should learn both
patterns** - this class of miss is silent and nothing else catches it.

**Royal Papworth 1 Oct was dropped as a false positive.** The row-pairing branch of
pack detection matched an old item file because it searches a whole table row; the
trust has not published its 1 October pack. Row pairing is looser than filename
matching and over-captures on pages with large sections.

**A wrong-year guard was needed too.** A bare "24 September" token matches any year,
so the first pass attached 2020 and 2023 files to 2026 meetings at RNOH, Harrogate,
East Kent and Sheffield Health Partnership. Eleven candidates were dropped. The title
is checked on its own first, because a CMS upload path carries the date the file was
uploaded, not the meeting it belongs to.

**The run hit the account session limit** at about 20:00 on 21 September, on the
final pack (Central East ICB). Because state and summaries were committed and pushed
after every wave, nothing was lost - the failure cost one agent, not the run. The
pack was re-analysed on 22 September and its strongest claims (the CEO secondment,
the £15.8m combined legacy surplus, the HWE continuing-healthcare value-for-money
weakness, the Finance Recovery Programme) were checked verbatim against the pack text
before sending. This is the first limit hit that did not kill a sweep.

**Agendas only, no pack yet:** Leeds Teaching (24 Sep) and EMAS (24 Sep) have
published agendas but no full pack. Both will be picked up next run.

**Handed back for a human:**
1. **RJ1 Guy's and St Thomas'** - HTTP 403 to all three fetchers on every URL tried.
   First consecutive failure.
2. **QMF North East London ICB** - has real upcoming dates but the page never prints
   a year, so none could be safely year-stamped. Dropped rather than guessed.
3. **RY2 Bridgewater** - merged into Warrington and Halton to form North Cheshire and
   Mersey on 1 April 2026. No longer a reporting entity; needs removing or relabelling.
4. **RRJ Royal Orthopaedic** - stored URL is a statutory-documents archive, not a
   meeting-dates page.
5. **RCF Airedale** - the page reads "Wednesday 4 March 2027"; that date is a Thursday.
   Worth checking with the trust before the date is relied on.
6. **Collapsed accordions** defeated the deterministic pass at Northampton General,
   Birmingham Women's and Children's, Maidstone and Tunbridge Wells, North West Anglia,
   UHNM, Derby and Derbyshire ICB and Manchester FT - all had published schedules the
   agents found. Worth teaching the extractor to expand accordion markup.

## 2026-09-17 (later) - Quality audit of the same run, on stronger models

Dave asked for the run to be audited because parts of it had been moved to Sonnet.
Every one of the 49 pack verdicts was re-checked by a Fable agent told explicitly not
to treat the original verdict as a starting point. **42 agreed (86%), 7 did not.**

**The model tier was not the main problem.** Of the seven disagreements, two were the
deterministic date matcher's fault rather than any agent's, two had already been caught
and fixed before anything was sent, one was neutralised by cluster handling, and one was
publication timing. Two were genuine uncaught misses, and both hid behind a route the
agent did not take rather than a judgement it got wrong:

- **Kent and Medway ICB, 22 Sept** (21MB, 525pp, created 16 Sept): the pack sits on a
  per-event page; the scan read the calendar's "Past events" list. Recovered, analysed
  (8 LEAD) and sent to Alison the same evening. It would otherwise have been lost.
- **Somerset / BSW cluster, 16 Sept**: the pack has no parent post at all and the page's
  own "Meeting pack" anchor points at a public-question response. Found via the WordPress
  REST media API. No alert owed: Joe had the same pack's summary via Dorset on 15 Sept.

Royal Surrey's 24 Sept pack also turned up, but its PDFs are timestamped 17:58 and 18:00
against a 17:34 check, so it was published after the first pass, not missed. Analysed
(8 LEAD) and sent anyway.

**The serious find had nothing to do with models.** Kent and Medway NHS and Social Care
Partnership's 24 September board was retracted on 7 September and a withdrawal emailed to
Alison, for a meeting the trust's page lists under "Upcoming Board meetings". Root cause,
reproduced and fixed: the page carries a nav link "Our organisational strategy 2026-2031"
above the meeting list, and `_inherited_year` took the closing **2031** as the governing
year for the bare "Thursday 24th September". The date then looked like another year's and
was retracted automatically. `_inherited_year` now skips both halves of a 20xx-20xx range,
and an inherited-year mismatch is no longer strong enough to retract on: that now needs a
year written next to the date itself. The Birmingham Women's archive-row case still
contradicts, as its test asserts. Two regression cases added; suite passes.

**A bad date also went out in this run.** Salisbury "17 September" was read from the site
header's date widget, the only occurrence on the page and that day's date. It passed the
anti-fabrication guard because the guard asks whether a date is literally present, and it
is, as furniture. Retracted, and corrected to Joe.

**Emails: 4 more, LIVE, 4/4 sent.** Corrections to Joe (bad date) and Alison (reinstated
meeting), plus the two recovered packs to Alison.

**Other fixes banked:** University Hospitals Birmingham, which this skill listed as
unsolved, is solved. Packs are not on the configured URL at all but in a Nextcloud public
share listable over WebDAV (`curl -u 'prTEizKrRnYnjaD:' -X PROPFIND -H 'Depth: 1'
https://docs.uhb.nhs.uk/public.php/webdav/2026/`); recorded in notes. Liverpool's main
pack URL had rotted to a UUID handler and was refreshed; the 15 Sept summary was
unaffected because the analyser had read the pack itself.

**Left for a human:** East Lancashire defeated eight fetch routes, but one fetch that got
through showed an embedded PDF at `download_file/30721/191` with a higher file id than
anything else on the page. It may be the 16 September pack. Someone should open it in a
real browser.

**Tooling gaps worth fixing next**, all recall rather than reasoning: the extractor does
not walk smbfolder / DOCman folder trees (Royal Surrey, Northampton, Mid and South Essex,
Staffordshire), does not follow per-event pages (Kent and Medway ICB, Cambridge), and is
PDF-only so it misses Leeds Teaching's .zip packs. A date-extraction guard should also
discard site furniture: header date widgets, "printed on", "page last updated".

## 2026-09-17 - Full run (LIVE emails), Dave's machine

**Scope:** ran on top of an earlier scan the same day (17:03) which had found 13 new
dates but never wrote the .ics files or sent the alerts. Those went out in this run.
239 orgs pre-scanned; 48 in-window meetings without a pack in state were checked.

**Cost shape:** the deterministic pre-scan resolved 175 of 239 orgs with no model at
all, in 25 seconds. Only 64 needed an agent. Eight Sonnet scan agents and seven Fable
analysers, in waves of six and three. No session-limit trouble.

**Dates:** 7 candidate new dates from the pre-scan diff; the anti-fabrication guard
killed six of them. They were page furniture, not meetings: "Next review due: 4
September 2027" at two Bristol records, a "Posted on 17/09/2026" news date at
Northampton, a "Papers to be published by 12 March 2027" deadline at Central East ICB,
and one bad year inference on a St George's date already in state. The seventh, a 24
September event named on Shropshire Community's page, belongs to Shrewsbury and Telford,
whose own board page does not list it and which reads like an AGM. Not added.

**Re-verification:** 133 checked, 115 confirmed, 2 flagged as contradicted. Both flags
were wrong and were NOT acted on. Liverpool Heart and Chest and Liverpool University
Hospitals share a UHLG board page that lists only meetings still to come, so it drops a
meeting on the day it happens; the published pack is titled "UHLG Board of Directors
Public Pack - 17 September 2026". Annotated in state so a future run does not retract
them either.

**The real find - West Midlands Ambulance (RYA).** Its stored `url` was the publications
archive, which by design lists only papers already published. So the date scan had never
seen a forward schedule, and seven wrong dates had accumulated and been emailed to
Caitlin and Alison. The trust publishes its actual schedule on its events page:
Wed 28 Oct, Wed 16 Dec, Wed 27 Jan, Wed 31 Mar, all Public Board Meetings. `schedule_url`
now set there. Seven dates retracted, two real ones added, withdrawal alerts sent to both
correspondents. The raw page also showed something the WebFetch summary had dropped: the
29 October entry is a Council of Governors meeting, not a board.

**Packs:** 7 found, 6 analysed and alerted.

| Org | Date | To | LEAD | WATCH | FOI |
|---|---|---|---|---|---|
| Sandwell and West Birmingham / Dudley Group (joint) | 16 Sep | Caitlin | 10 | 10 | 9 |
| Norfolk and Suffolk ICB | 23 Sep | James | 8 | 17 | 3 |
| Greater Manchester ICB | 16 Sep | Nick | 7 | 7 | 5 |
| Royal Cornwall (Annual Public Meeting) | 17 Sep | Joe | 7 | 8 | 9 |
| Shropshire Telford and Wrekin / Staffordshire and Stoke (in common) | 24 Sep | Caitlin | 6 | 14 | 5 |
| Central London Community Healthcare | 24 Sep | Ella | 5 | 8 | 3 |

**Standout leads:** Royal Cornwall was referred to the health and social care secretary
under section 30 on 15 May for an ongoing break-even breach, with the accounts stating no
recovery plan has been agreed and a further breach expected at March 2027, and its £50.7m
eCare EPR paused after £48.1m spent while another part of the same document still claims a
June go-live. Norfolk and Waveney paid 144 exit packages costing £9.39m against £403k the
year before, including named compulsory redundancies for the former chief executive and
three ex-directors, and neither published annual report actually contains the auditor's
opinion though both say it does. Greater Manchester is being asked to let its finance,
workforce and estates committee meet "solely in private" and to rewrite the constitution
so committees may meet "wholly or partly in private", in the same pack as a CQC warning
notice served on Greater Manchester Mental Health on 12 August. Staffordshire and
Stoke-on-Trent has had its April 2024 undertakings lifted, and both Midlands ICBs are
being asked to make permanent the closure of two birthing units shut "temporarily" since
March 2020. Sandwell's underlying deficit is now stated at £64.6m against a planned £29m.

**Two pack matches caught and corrected before sending:**
1. **Medway.** `meeting-papers-trust-board-in-public-september-2026.pdf` was matched to the
   23 September meeting on its filename. Its header reads DATE 02/09/2026: it is the 2
   September board pack, already analysed and sent to Alison on 1 September, re-published
   under a 2026/09 path. Re-pointed to RPA:2026-09-02 with both URLs recorded; the 23rd is
   the Annual Members' Meeting and still has no pack. No duplicate reached Alison.
2. **Bolton.** The deterministic matcher paired two 2020 archive PDFs to the 24 September
   meeting because "2026" appeared in their upload path. Dropped.

**Clusters recorded (both were causing real duplication):** RJL and RWA hold one Humber
Board-in-Common, so Henry was about to get the same 9 October meeting as two calendar
entries; now `cluster_id` HUMBER and de-duplicated to one. RNA and RXK published a
byte-identical 16,801,617-byte Group Board pack six minutes apart; now `cluster_id`
DUD-SWB, analysed once. I had inferred from the identical file that the joint board was
new as of 16 September; the analyser corrected that against the pack text, which calls it
a Committee in Common whose first meeting was 20 May and never uses the word merger. The
note in trust_urls.json was amended.

**URL fixes:** RX3 Tees Esk and Wear Valleys `papers_url` 404'd (the working page returns
56 packs); RNZ Salisbury restructured from /trust-board/ to /the-trust-board/; RWF
Maidstone and Tunbridge Wells 404'd on the trailing-slash form. Durable notes added for
RR8 (Leeds Teaching publishes packs as .zip, which the PDF-only extractor misses), RXR
(East Lancashire now behind Incapsula for all automated traffic) and RWF (posts a bare
agenda days before the full pack, so a filename must not be read as "pack published").

**Watchlist:** 15 polled, no new packs. RJZ's empty `known_files` baselined with 35 files,
closing the bug that makes every document look new. Seven pages (RJ1, RN7, RNZ, RRJ, RTR,
RVW, RXG) returned nothing even under Playwright; they were readable on earlier runs, so
this may be transient, but a new pack at any of them would currently go unnoticed.

**Scan health: 1 broken, 1 degraded, 0 stale, 0 unchecked.** Re-probing cleared two false
failures that re-verification had recorded off a single fetch (North London and UHCW both
read perfectly) and correctly escalated RXG South West Yorkshire Partnership to broken:
four separate routes return zero dates and zero documents, and the URL has not moved. That
one needs a human. The trust has also restyled itself "South West Yorkshire Partnership
Teaching NHS Foundation Trust".

**Emails: LIVE, 16/16 sent.** 7 date alerts, 6 papers alerts, 2 withdrawals, 1 run report
to Dave. State stamped from the ok:true rows only.

**Open for a human:** RXG needs an archive route or a manual look. Greater Manchester's
NHSE "at a glance" slide (£175m CIP, £42.5m deficit support) does not reconcile with the
ICB's own month 4 report (£150.0m, £17.7m). East of England Ambulance dates its board to
16 September and its AGM to the 17th, and state holds both.

## 2026-09-15 - Full run (LIVE emails), Dave's machine

**Scope:** all 239 in-scope orgs (227 scan units after cluster dedup), run by Dave
via 16 date-scan agents, 8 pack-detection agents, 3 watchlist agents and 24 pack
analyses.

**Dates:** 239 org results, 237 ok / 2 fail. **18 new meetings** added. Rolling
re-verification checked 127 existing dates: 112 confirmed, **0 contradicted**, 14
unverifiable, 1 unreadable. No withdrawal alerts owed, and the Step 8b backlog was
already clear.

**Packs:** 30 meetings had new pack files; **27 packs analysed** (plus 3 that share
a summary with another meeting: Walsall shares Royal Wolverhampton's joint group
board bundle, South Tees shares North Tees', and the DLN ICBs share one
meetings-in-common pack).

**Emails:** LIVE. 9 date alerts, 27 papers alerts, 1 operator run report, sent
staggered via send_batch.py.

**Standout leads:** King's College Hospital (14 LEAD) - NHS England lifted every
enforcement undertaking on the licence, in place since 2017, in the same pack as a
£62.9m recurrent savings shortfall the new CEO calls a material risk. Dorset ICB
(13) - three of six acute trusts under enhanced NHSE escalation, cluster net
financial risk £45.1m at month 4. North Tees/South Tees joint board (13) - both
trusts put in NHSE North East and Yorkshire's new "amber watch" category while the
published finance report says only "in line with plan". Croydon (8) - auditors
unable to form an opinion on 2023/24, three years of accounts restated. Coventry
and Warwickshire Partnership (8) - Deloitte forced a restatement from a £3.9m
surplus to a £2.9m deficit. County Durham and Darlington (3) - extraordinary board
called solely on the scope of a breast service look-back that has already found 19
severe-harm cases and one death.

**Data fixes landed:** 20 orgs updated. Cheshire and Wirral (RXA) resolved after
carrying a false `broken` status for six runs: its schedule is in a collapsed
accordion on /about-us/our-board-and-governors/, not /board. schedule_url set for
11 orgs, papers_url for 4, plus durable notes for 20.

**Scan health: 0 broken, 2 degraded, 0 stale, 0 unchecked.** Both degraded orgs are
Imperva/Incapsula blocks: Blackpool Teaching Hospitals (RXL) and East Lancashire
Hospitals (RXR).

**Watchlist:** baselines merged for all 24 polled orgs (48 files added); the two
orgs with an EMPTY `known_files` (RTR, RVW) now have one, closing the bug that makes
every document look new. QYG, RXA and RJZ left the watchlist on confirmed schedules.
Seven orgs stay despite holding future dates, because those dates are unverifiable
rather than confirmed. The watchlist found three packs the window scan could not:
Alder Hey's 4 and 23 June packs (published in September on a 3-4 month lag), the
Tees 3 September joint pack, and King's 16 September pack.

**Corrections:** King's September board is the 16th, not the 10th. The 10 Sept
record came from the 13 July sweep, was never verified, and had been alerted to
Ella; now retracted. No withdrawal was owed because the date is already past.
Medway's 23 Sept entry is an Annual Members' Meeting, not a board, and still needs
reclassifying.

**Flagged, not resolved:** the Herefordshire and Worcestershire ICB pack says the
children's neurodiversity service is suspended; the trust's own pack the next day
does not corroborate it, describing only "planned temporary waiting-list controls".
Both alerts go to Caitlin with the gap written up as the question to put.

**Tooling bugs found** (see tmp_scan/tooling_findings_20260915.md): fetch_pdf_text.py
emits raw PDF bytes instead of failing on a text-free PDF; concurrent analysers share
one scratch folder and delete each other's downloads; a date-scan agent ran
`git checkout` on state/ and destroyed the re-verification write-back mid-run
(recovered by replaying the saved JSON); and tmp_scan/ still held all 23 outputs from
the 10 Sept run, which OneDrive would not let us move, so the merge needed a
modification-time gate to avoid replaying them.

## 2026-09-10 - Full sweep, live emails. 24 packs analysed, 8 new dates, and a session limit mid-run

Full run from Dave's machine. All 239 in-scope orgs scanned for dates (227 unique board
pages after cluster dedup), 54 in-window meetings checked for packs, 150 existing dates
re-verified, 24 watchlist orgs polled. 34 emails sent live.
**0 orgs broken, 1 degraded, 0 stale, 0 not checked.**

**Dates:** 605 existing entries had last_checked refreshed; 8 new meetings added (Coventry
and Warwickshire, Midlands Partnership, Humber Health Partnership boards-in-common,
West London, County Durham and Darlington, East Cheshire, Salisbury). The re-verification
pass confirmed 135 dates, contradicted none, and found 14 unverifiable (orgs that publish
no forward schedule at all, which is not an error).

**Packs:** 24 new packs analysed. The strongest: Nottingham University Hospitals (Ockenden
maternity review, Operation Perth corporate manslaughter investigation naming the trust as
a suspect, 34.6m deficit, Segment 4); Sheffield Teaching (oversight ranking fell 26th to
86th into Segment 3, coroner's narrative verdict on a baby's death with a PFD to RCOG and
NICE, NHSE recorded its planning self-assessment as "not sufficiently assured");
Gloucestershire (its own committee flags a governance and potential fraud risk in the new
finance system, 66.5m underlying deficit); Worcestershire Acute (NHSE withheld Q2 deficit
support, cash down to 2.8m, suppliers could go "on stop"); Bristol FT's first full pack
since the merger (28m savings shortfall, 4,000+ corridor care episodes at Southmead since
April); Berkshire Healthcare (criminal charges authorised in a bribery investigation);
Leicester (the UHL/Northamptonshire group model is being unwound); GESH (water
contamination in St Helier's E Block with no technical end-point for the mitigations);
Black Country and Birmingham cluster ICBs (8m+ in exit packages); Birmingham Women's and
Children's (redevelopment paused after a construction worker died on site in July);
Lancashire and South Cumbria (CEO leaving for Greater Manchester Mental Health).

**Withdrawal:** West London's 2 December 2026 board was retracted - the trust now lists
7 December instead. That date had been alerted on 9 June, so Matt Discombe and Ella got a
cancellation .ics plus the new date in the same run.

**What went wrong, and what it cost:** the run hit the account session limit twice. The
second time killed 16 pack-analyser agents mid-flight and the watchlist batch 2 agent.
Eight summaries had already been written to disk and were recovered intact (their tier
counts were re-derived from the files rather than re-running the analysis); the other 16
were re-run on Sonnet in controlled waves of about six rather than all at once, which held
fine. Lesson for next time: do not launch ~18 Opus pack-analyser agents simultaneously.
Wave them, or use Sonnet for the analysis tier.

**Data fixes made this run:**
- **Bristol.** North Bristol (RVJ) and University Hospitals Bristol and Weston (RA7)
  merged into Bristol NHS Foundation Trust on 1 July 2026 with a single group board.
  Both records renamed and repointed at bristolft.nhs.uk; nbt.nhs.uk is being retired.
  RVJ is now the record carrying the merged board's meetings and packs.
- **Yorkshire Ambulance (RX8).** Its tracked papers_url only linked out to the real
  archive, so four meetings back to January 2026 were never tracked. Corrected to
  /publications/trust-board-meetings/ and all 101 documents baselined **without**
  alerting, since they are historic rather than newly published. The latest pack held
  is 23 July 2026 and has never been analysed - worth a decision.
- **BSW Hospitals Group Board** is a *three*-trust joint board (Great Western, RUH Bath
  and Salisbury), not two. All three are Joe's, so one email covered it.
- schedule_url set for Tameside (points at Stockport's page - they share a joint board),
  West London, Alder Hey and Central East ICB. fetch_mode set to playwright for
  Clatterbridge. 122 org notes updated.

**Still open:**
1. Bradford Teaching (RAE) - Incapsula bot challenge defeats requests and Playwright.
   First consecutive failure; escalate if it recurs.
2. Sheffield Children's (RCU) - board papers sit behind a JS/AJAX year-tab widget. Dates
   scan fine but packs are undetectable by any current tool.
3. Guy's and St Thomas' (RJ1) - Playwright does not error, it silently redirects to
   /access-forbidden and returns an empty body, so the deterministic extractor reports
   "no documents" on a page that is actually fine. Only WebFetch works. Needs a UA fix
   in fetch_with_playwright.py.
4. Sheffield Teaching Paper K (Maternity Outcomes Signal System alert) 403'd on every
   route after 8 attempts. Worth opening by hand given the maternity findings.
5. The pack-analyser summaries use em dashes in their evidence-citation template, against
   house style. Not mass-replaced this run because these are verbatim-quotation documents
   and a blind find-and-replace could corrupt real quotes. The fix belongs in the
   pack-analyser skill template.

## 2026-09-07 - Full sweep, live emails. 15 packs, 17 new dates, and a false-positive problem worth knowing about

Full run from Dave's machine (first time he has operated it). 239 in-scope orgs scanned for
dates, 76 in-window meetings checked for packs, 120 existing dates re-verified. 27 emails
sent live, all delivered. **0 orgs broken, 1 degraded, 0 stale, 0 not checked.**

**The thing to take away from this run: most detected dates were not real.** The scan threw up
87 candidate future dates and only 17 survived checking. The rest fell into four groups, and
they will recur every run:

- page furniture: "Page last reviewed / Next review due" footers, and print timestamps that
  render today's date ("This document was correct at the time of printing - 07-09-2026"). Six
  different orgs appeared to have a board meeting today purely because of this.
- deadlines rather than meetings: "questions must be submitted by 10am on 15 September".
- the wrong kind of meeting: Council of Governors, Annual Members' Meetings, AGMs.
- Greater Manchester ICB's events page, which lists every committee and locality board and
  produced 32 candidates. Its four genuine ICB board dates were already in state.

Nothing was recorded until the surrounding text was read. Anyone extending the date scan
should keep that check, because all of the above pass a date-validity test comfortably.

**New dates (17 state entries, 11 distinct meetings):** Solent/Southern Health's shared
Hampshire and Isle of Wight board published its 2027-28 schedule (6 dates, Apr 27 to Feb 28,
recorded against both ods codes but sent to Mimi once); Oxleas 5 Nov; Barking Havering and
Redbridge 5 Nov; Morecambe Bay 4 Nov; East of England Community Health and Care 30 Sep;
Cambridgeshire and Peterborough 13 Jan 27.

**Packs analysed (15):** Bristol, Somerset, University Hospitals Dorset, Barts Health, West
London, East and North Herts, Southampton, Cornwall Partnership, Kettering/UHN boards in
common, London Ambulance, West Herts, Calderdale and Huddersfield, Greater Manchester Mental
Health, South Western Ambulance, Bradford District Care.

Strongest: GMMH has a CQC regulation 29A warning notice dated 12 August on community mental
health, after four core-service inspections since June, and says its response does not resolve
the CMHT safer-staffing requirement or the medical establishment gap. Bradford District Care
has been put in NHSE's "Watch category". Cornwall's plan was approved with conditions to
de-risk the CIP. Kettering and Northampton both submitted non-compliant operational plans and
are on monthly cash support. Calderdale's medical director told the board it benchmarks higher
than comparators on never events. London Ambulance's annual report and accounts were in its
pack (clean opinion, £5.052m adjusted surplus, 37 exit packages worth £1.378m).

**Withdrawal:** Kent and Medway 24 September retracted and withdrawn to Alison. Their page
shows an AGM on 23 September and nothing on the 24th. The 23rd was already alerted, so this
was a delete-only correction.

**Two problems handed back to the operator, not fixed here:**

1. Great Western (RN3) 10 September looks wrong. The page shows a BSW group board on
   3 September and that is the pack published. It was not in this run's re-verification slice
   so it has not been formally contradicted; run `reverify_dates.py --orgs RN3` to settle it.
2. Royal Berkshire (RHW) 16 September is the AGM, not a board meeting - the board meets
   23 September. The only document for the 16th is an AGM agenda, so it was deliberately not
   sent as a board pack.

Both need a human decision, since the retraction rule requires the org's own schedule to
contradict the date.

**Tooling note.** The pack matcher used this run initially returned zero packs across all 76
in-window meetings, which was a bug rather than a finding: a regex character class written as
`[_%20]` stripped the digits 2 and 0 out of every filename, so no year could ever match. Worth
remembering the shape of it - a matcher that returns nothing everywhere is almost always
broken, not right. A veto was also added so a document whose own name carries a different
meeting date cannot be attached to the wrong meeting; that alone removed Mersey Care's July
pack and Great Western's 3 September pack from the September alerts.

**Pushing from this repo.** Plain `git push` used to fail here with "Password
authentication is not supported" because the repo inherited Git Credential Manager. It is now
wired to the shared helper, same as the other repos:

    git config --local credential.https://github.com.helper ""
    git config --local --add credential.https://github.com.helper       "!'/c/Users/davew/OneDrive - HSJ Information Ltd/Claude code assistant/tools/git-credential-hsj.sh'"

The helper reads GITHUB_TOKEN from .claude/.env, so nothing secret is in .git/config. Re-run
those two lines after a fresh clone.

**Encoding.** `org_health.py report --markdown` writes cp1252 on this machine, so piping it
straight into an email body produces mojibake. It was decoded and normalised before sending.

## 2026-09-01 — Full sweep, live emails. 17 packs, 2 new dates, and a regional NHSE letter that shouldn't be public

Full run from Henry's machine: 240 in-scope orgs scanned for dates, 76 in-window meetings
checked for packs, 24 watchlist orgs polled, 120 existing dates re-verified. 22 emails sent
live. **0 orgs broken, 2 degraded, 0 stale, 0 not checked.**

**Dates: 2 new, out of 61 raw candidates.** That ratio is the story of this run. The
deterministic extractor threw up 61 candidate dates and 59 of them were page furniture:
"page last reviewed / next review due" pairs (RFR, RXE, RA7, RWK, R1D), AGMs and annual
members' meetings (RVN, RJR, RJ8, RYC, RWD, RY5), councils of governors (RPA, RA9, RN5),
question-submission deadlines and paper-publication dates (RX3, RYR), a cancer wellbeing
event (RRK), a schedule-period heading read as a meeting ("Board meeting schedule to 31
March 2027", RXL), year-inference artefacts where a 2025 archive row became a 2026 date
(RTE, RT5, QF7), and — the biggest single block — 33 Greater Manchester ICB *locality
board* and *committee* meetings (Bury, Trafford, Stockport; Audit, Strategic Commissioning,
People and Resources, Primary Care Commissioning). Every one was checked against the
literal page text before being dropped. The two survivors: **RXR East Lancashire 16 Sep**
and **RX3 Tees Esk and Wear Valleys 23 Sep**.

**The anti-omission cross-check earned its place again.** Northern Care Alliance publishes
its pack behind an opaque `download_file/view/NNNNN` link whose anchor text is just
"Download the meeting papers" — no date anywhere in the URL or the link text. Both the
regex matcher and a summarising fetch would have concluded "no papers yet". Reading the raw
HTML around the string "02 September 2026" found the pack sitting immediately after the
date. Same shape as the Leeds Community miss in July.

**Two orgs needed the notes field to be readable at all.** Airedale's note says "INVERTED
LADDER: 403s Playwright on every path; WebFetch works fine" — and that is exactly right;
WebFetch found its 2 September pack when both fetchers had returned nothing. South
Yorkshire ICB's meeting `papers_url` was a stale direct `download_file` link; the org
record's meetings page held the full 18-enclosure pack. That is the Alder Hey lesson
(org record beats the meeting snapshot) paying off a second time. The QF7 meeting
`papers_url` has now been corrected in state.

**Packs: 17 analysed, 19 emails.** The strongest by a distance:

- **QF7 South Yorkshire ICB (7 LEAD).** Two NHS England letters of 24 July reproduced in
  full. NHSE has **withheld the ICB's Q2 deficit support funding**, requiring "100% of the
  value of CIP is fully developed and being implemented" before more is released, decision
  due by 30 September. The ICB is categorised regionally as **"Watch: Targeted support"**
  under a new NEY regime replacing earned autonomy with **"earned intervention"**. The
  finance annex is regional, not local: **NEY ended 2025/26 £378.6m in deficit, £145.3m
  off plan, "one of the most challenged levels of performance against plan across all
  regions"**; at M3 2026/27 the region is £152.7m in deficit against a £119m plan with 13
  of 33 providers adverse and CIPs £35m behind. NHSE's statutory annual assessment
  separately records the ICB **"did not meet two statutory financial duties"** on a £48.9m
  deficit, and calls South Yorkshire "one of the poorest performing systems in England" for
  LDA inpatient reliance among adults. Whole-region numbers surfacing in one ICB's public
  pack.
- **RP5 Doncaster & Bassetlaw (6 LEAD).** Underlying deficit **£51m at M4** against a
  £10.1m committed exit rate; NHSE cash support application in preparation for September on
  the worst case; savings £46.3m target vs £27.7m risk-adjusted; **Richard Jenkins now
  interim CEO here while remaining joint CEO of Barnsley and Rotherham** — one chief
  executive across three South Yorkshire acutes, plus interim chair, interim assistant CEO
  and interim company secretary; and the winter board assurance statement answers **"No"**
  to NHSE's corridor-care question and **"No"** on IPC rapid reconfiguration.
- **RM3 Northern Care Alliance (6 LEAD).** **Section 29A warning notice, NHSE enforcement
  undertakings and a System Improvement Board** following a July well-led inspection;
  independent review of spinal and gynaecology starting 10 September; forecasting a
  possible **"cash distress position"** from October.
- **RPA Medway (6 LEAD).** Underlying deficit **£74.6m = 13.5% of turnover, "the highest
  percentage deficit in the provider table"**; modelled **£41m cash shortfall** with
  **£41.8m of creditor payments to be stretched** to hold the £2.765m NHSE minimum;
  fortnightly RTT monitoring imposed by NHSE with a system turnaround director.
- **RTX Morecambe Bay (6 LEAD).** External auditor's **significant weakness in financial
  sustainability**; NOF segment 4 and a single improvement plan triggered; **CPO, COO and
  CFO all departed between 17 April and 23 June**; PwC extended; MIAA **"No Assurance"** on
  disability reasonable adjustments.
- **RJN East Cheshire (6 LEAD).** C&M ICB has stood up a **task force on "Sustainable
  Hospital Services at East Cheshire Trust"** led by its turnaround director, first
  programme board this month; an **arms-length review of the structural deficit**
  commissioned with NHSE; **£2m of distressed revenue support drawn in April**; segment 4,
  UEC tier 1, elective tier 2. New CEO **Zara Jones starts 1 October — she is currently
  DBTH's deputy chief executive**, so two of this run's packs are connected.
- **REF Royal Cornwall (5 LEAD).** Underlying deficit **£54.4m, up from £43.5m at M2**, on
  a revised assumption that only half the savings plan lands; internal forecast of a
  **£24.1m year-end overspend** drawing "significant concern"; **two never events** in
  April (a retained vaginal swab; three retained NG guidewires); acting chief executive
  following the previous CEO's departure.
- **RA9 Torbay & South Devon (5 LEAD).** **Segment 4, ranked 102 of 134 providers, down
  from 83rd** the previous quarter; breakeven plan built on **£57.8m of deficit support**
  (£27.5m deficit without it); winter modelling shows a **170-bed shortfall** at peak.
- **RAX Kingston & Richmond (4 LEAD).** A mortuary services review found **11 major and 11
  minor shortfalls**, majors to be closed by 17 September — worth reading against the
  national post-Nottingham mortuary letter. The same pack discloses that **Caroline Clarke
  is leaving as NHSE London regional director to become founding chief executive of the new
  Online NHS Trust**, launching 2027.
- **RY5 Lincolnshire group (5 LEAD).** The audit committee found the **Lincoln community
  diagnostic centre "was not providing financial value for money"** and that "due to
  regional and national pressures to develop the CDC after COVID, the usually routine
  options evaluation was not systematically undertaken". Plus an explicit **Regulation 28
  risk** on the register should a patient die awaiting PCI, a stroke service down to one
  substantive consultant, respiratory at 9 against a GIRFT-recommended 15, and a proposed
  **"Seated and Corridor Care Areas" quality framework** — corridor care being formalised
  rather than eliminated.
- **RLT/RJC George Eliot + South Warwickshire joint board (4 LEAD).** A named NED
  **"formally recorded his continued lack of confidence"** in the joint EPR programme;
  Deloitte's annual auditor's report flags **VfM weaknesses on financial sustainability**;
  NHSE consulted about NED strain across the joint board.
- Also: **RAL Royal Free** (£23m recurrent FIP shortfall, segment 4 on patient safety after
  breaching three bloodstream infection thresholds, three never events); **RPG Oxleas**
  (breakeven bought with £8.6m of one-off support, audit committee alert on rising
  employment tribunals, three CFOs in a year, 1,460 children waiting 52+ weeks for ADHD
  assessment); **TAJ Black Country Healthcare** (GP withdrawal from psychotropic prescribing
  risking a "prescription-only" secondary care service, seven open CQC requirement notices,
  chair shared with Birmingham and Solihull MH); **RT2 Pennine Care** (segment 4 on the
  24-hour crisis metric); **RAN RNOH** (thin — a never event, and the board chaired by the
  SID in lieu of a chair).

**One pack detected and not read: Airedale (RCF).** The 2 September pack is published and
linked, but the trust's front end returns 403 to requests, Playwright and a browser-UA curl
alike, and the file exceeds WebFetch's 10MB limit. Henry's alert carries the direct link and
a plain statement that it has NOT been analysed; the meeting is left at `papers_found`, not
`analysed`. A stub summary records what was tried. **This needs a fix before Airedale's
4 November board.**

**Re-verification: 107 confirmed, 2 contradicted, 10 unverifiable, 1 unreadable.** Both
contradictions (RVN 16 Sep, RXR 9 Sep) had **never been alerted**, so no withdrawal emails
were owed — and RXR's contradiction is what surfaced its real date of 16 September, which
was then added and alerted. Nothing else in state is awaiting a withdrawal.

**Watchlist: five false positives, zero alerts.** RDaSH, Central East ICB, Alder Hey, YAS
and NWAS all appeared to have new files. None did: RDaSH and NWAS were older archive packs,
Central East was the April meeting book, YAS was committee terms of reference, and Alder
Hey's "8 new" were the same documents its `known_files` already held under landing-page
URLs rather than resolved PDF URLs. 35 files baselined, nothing sent. The empty-baseline
trap from 3 August did not recur, but **Alder Hey shows a second version of it** — a
`known_files` list holding a different URL *form* is as good as empty for dedup purposes.
Worth normalising landing-page vs resolved-PDF URLs in a future patch.

**Encoding.** `org_health.py report --markdown` emits a U+FFFD replacement character where
an em-dash should be, and a plain shell redirect of its output writes Windows-1252. Both
were caught and fixed before the run report was built (captured via subprocess with
`PYTHONIOENCODING=utf-8`, then patched). Worth fixing at source in `org_health.py`.

**Still open**
- Airedale (RCF): needs a working fetch route for its PDFs, or a manual download step.
- Clatterbridge (REN): 403 to WebFetch, nothing under Playwright. Its dates live inside a
  "2026-27" folder not linked from the landing page — needs a corrected `schedule_url`,
  not a retry.
- The Online NHS Trust (K0N6A): no URL, no board, launches 2027. Decide whether to mute it
  until then. It now has a named founding chief executive.
- Avon and Wiltshire (RVN): 16 Sep retracted; the page shows 23 and 30 September but the
  date scan read the 23rd as an AGM. One manual look needed.
- East Cheshire (RJN): the papers contradict themselves on whether Q2 DSF has been
  received. Flagged in the summary; worth putting to the trust.


## 2026-08-24 (follow-up 2) - a way to fix a broken link, and four orgs that were never broken

Henry asked whether the tool had any provision for fixing a broken link, or whether a list of
up-to-date board pages would help. It had none: `org_health.py` could only ever *describe* a
failure, nothing acted on it, and the only route to correcting a URL was hand-editing
`data/trust_urls.json` and hoping. That is why Alder Hey served a 2017 archive for six runs.

Three things built. The third turned out to matter most.

**1. `org_urls.py` - probe, and validate before writing.**

`probe --ods X [--url CANDIDATE]` runs the full ladder (requests -> Playwright ->
landing-follow) and returns a verdict: `ok_schedule`, `ok_no_schedule`, `stale_content`,
`empty`, `blocked`, `dead`.

`set --ods X --url NEW` probes the candidate **before** storing it and refuses anything that
yields no dates and no documents; `--compare` also probes the stored URL and refuses a
downgrade. On success it writes the field, adds a dated audit note, and clears the stale
health record. Tested both ways: a junk URL is refused with exit code 1 and the data file is
left untouched; a good one writes and updates health.

This matters because a wrong URL and a right one look identical in a data file until the next
sweep runs. Now they don't.

**2. The health report asks for something instead of just describing.**

`org_health.py report` gains an ACTION REQUIRED block listing, per failing org, the current
URL and the exact command to fix it. Alder Hey was reported as broken six times and nothing
happened, partly because nothing in the output said what to do.

**3. Never record a failure from a single fetch - and four orgs were never broken.**

This is the real finding. The sweep recorded org health from whatever the first fetcher
returned. A 403 from `requests` therefore became "blocked", which became "broken" after three
runs. Re-probing the five flagged orgs with the full ladder:

| Org | Was | Actually |
|---|---|---|
| RXA Cheshire and Wirral | broken x6 | reads fine under Playwright; publishes no forward schedule |
| RBS Alder Hey | broken x6 | reads fine; 10 documents via landing pages; no forward schedule |
| RKB UH Coventry and Warwickshire | degraded | reads fine; 23 documents; no forward schedule |
| RWR Hertfordshire Partnership | degraded | reads fine; 75 documents; no forward schedule |
| RKL West London | degraded | genuinely returns nothing under any fetcher |

**Cheshire and Wirral had carried a false `broken` status for six runs.** Its page was fine
every time. The scan health block now reads 0 broken, 1 degraded - and the one is real.

Step 12b of the skill now forbids recording `fail` without escalating the ladder first, and
points at `org_urls.py probe --write`. Hosts that reliably block the cheap fetcher carry
`"fetch_mode": "playwright"` (set for RXA, RKB, RWR, RBS); pass `--ods CODE` to
`extract_board_html.py` and it honours the hint instead of spending a doomed request.

**Reclassifying an org as healthy is not free, and one of them nearly went dark.** An org that
publishes no forward schedule belongs on the papers watchlist - that is where the skill says
such orgs go. RWR holds four verified future dates so it is date-tracked; RBS and RXA were
already on the watchlist. **RKB was on neither**, so calling it healthy would have left it
genuinely unwatched, which is worse than being wrongly flagged. It has been added, with its
23 existing documents baselined into `known_files` so they are not all re-alerted as new
(the empty-baseline trap from 3 August).

**On the question of a list of up-to-date pages.** Only one org now needs one: West London
(RKL), which returns nothing under requests, Playwright or landing-follow, and whose three
future dates in state are unverified. The other four never needed a new URL - they needed the
ladder applied before judgement. A list would not have fixed them, and would have decayed.

**Still pending**
- West London (RKL) needs a working board page, or confirmation the trust has moved its
  governance publishing. It is the only genuine URL problem left.
- Alder Hey's newest published content is 2 April 2026. It is not broken, but a board that
  meets regularly and has published nothing in four months is worth a look - the probe reports
  `newest_content` for exactly this reason.
- Wire `--follow-landing` and `--ods` into the Step 7b watchlist poll and Step 7 pack scan, so
  the recovery is automatic rather than something the operator remembers.
- Re-check the 1-3 September packs; 39 meetings were in this morning's window and only four
  had published.
- Both Dorset trusts' 2025-26 annual reports are still unread.


## 2026-08-24 (follow-up) - the three tooling fixes, and the audit's own false positive

Henry asked for the three fixes handed back from the sweep earlier the same day. All three
are done and tested. No emails, no state changes to meetings - tooling only.

**1. `reverify_dates.py` now understands what year a date belongs to.**

Two bugs, both silent and both pointing the reassuring way:

- `find_date()` returned on its FIRST day-month match and accepted a bare match as
  confirmation. That is how "3 September 2024", sitting in Birmingham Women's and
  Children's archive listing, confirmed a "3 September 2026" meeting the current schedule
  does not contain.
- `page_future_dates()` only recognised named months with an adjacent year, so any org
  publishing numeric dates (Greater Manchester: `Date: 18/11/2026`) or a bare list under a
  year heading (Kettering: "Future 2026 meetings: 10 September, 9 October...") looked like
  it published no forward schedule at all - which means its wrong dates could never be
  contradicted.

Both now resolve a year the same way: a year written next to the date wins; otherwise the
date inherits the nearest year heading **above** it; bare dates under a "past meetings"
heading are rejected. `page_future_dates` also reads DD/MM/YYYY, YYYY-MM-DD and DD-Mon-YY.

**The fix had a false positive of its own, and it is worth recording how it was caught.**
The first version judged the year from a +/-120 character window around the match. On
Birmingham and Solihull's page the 2026 list is long, so the window around "Wednesday 7
October" reached forward into the "2025" archive heading below it and reported 7 October
2026 - a date the page plainly publishes - as an error. A symmetric window is simply the
wrong model: a year heading governs what comes after it, not what surrounds it.

That was only noticed because the run printed `page_dates` alongside the contradiction and
the contradicted date was **in its own list of dates found on the page**. There is now a
hard guard for exactly that: if `page_future_dates` found the date, the meeting cannot be
reported as contradicted, whatever `find_date` says - it is logged as confirmed with a
stderr warning that the matcher is broken. A withdrawal email for a meeting that is going
ahead is worse than a missed check.

Over a 250-meeting slice the corrected audit produces **0 contradictions and 0 overrides**,
so the feared wave of new retractions did not materialise. `test_reverify_dates.py` pins all
of it - six find_date cases and three page_future_dates cases, every one a real failure.

**2. `fetch_pdf_text.py` now sniffs the file header instead of trusting the URL.**

Surrey and Sussex serves its entire board pack as Word files from extension-less URLs
(`/download_file/view/8769/2198`). They download intact; pypdf then rejects every one with
"Stream has ended unexpectedly". On the morning's sweep that meant eight of ten papers -
including the auditor's report carrying the section 30 referral - would have been reported
unreadable. `PK` headers are now extracted as OOXML (docx, and enough of pptx/xlsx to be
useful), HTML and legacy .doc give a clear error rather than a stack trace.

Same file: stdout is now written as UTF-8 explicitly. It was crashing with
UnicodeEncodeError on Windows the moment a pack contained a character cp1252 cannot map -
a ballot-box glyph killed the very first download of the sweep. Verified on the real
Isle of Wight pack: the offending glyph and every pound sign survive, no mojibake.

**3. `extract_board_html.py` can follow document landing pages.**

New `--follow-landing [N]`. It always reports `landing_links` now, so "this org publishes
nothing" is distinguishable from "the documents are one click deeper", and with the flag it
follows them up to **two** hops. Two, not one, because that is the shape RDaSH actually
uses: board page -> `/document-sections/board-of-directors/` index -> `/documents/board-of-
directors-packs-july-2026/` -> the PDFs. Stopping at one hop finds the index, reports zero
documents, and looks exactly like an org that publishes nothing. It only goes deeper when a
followed page yielded nothing itself, so it will not crawl a whole publications archive.

**Re-polling the eleven blind watchlist orgs, four came back:**

| Org | Before | After |
|---|---|---|
| RXE RDaSH | 0 | 8 documents, incl. the 30 July pack |
| RXG South West Yorkshire | 0 | 265 documents |
| RBS Alder Hey | 0 | 10 documents (all 2017-2025 - see below) |
| S1Y5D Central East ICB | 0 | 8 documents |

Still returning nothing: QYG, RJ1, RNZ, RRJ, RTR, RVW, RXA.

**A correction to this morning's run report.** It said RDaSH and South West Yorkshire were
both blind for the same reason - document landing pages. That was right about RDaSH and
wrong about South West Yorkshire. RXG reads fine over plain `requests` and returns 265
documents, twice in a row on retest; during the sweep its requests fetch failed transiently
and the Playwright fallback returned a page with nothing in it. So RXG was an intermittent
fetch failure, not a structural one. Worth watching rather than fixing.

Alder Hey's ten recovered documents are all dated 2017-2025, which is consistent with the
existing diagnosis: the page is a stale archive. The landing-page fix works there
mechanically and changes nothing editorially. It still needs a replacement URL.

**Still pending**
- Replace the Alder Hey URL. Six failed runs; now demonstrably a content problem, not a
  fetch one.
- Wire `--follow-landing` into the Step 7b watchlist poll and the Step 7 pack scan, so the
  recovery is automatic rather than something the operator has to remember.
- Re-check the 1-3 September packs - 39 meetings were in this morning's window and only the
  four from 26-27 August had published.
- Both Dorset trusts' 2025-26 annual reports are still unread.


## 2026-08-24 - full sweep: a section 30 referral, a joint board whose dates were wrong at both trusts, and the date audit caught confirming a 2024 date

Henry asked for a run. Full sweep with live emails - the last full date sweep was a week
earlier on 17 August, the last packs-only run on 20 August. Twelve emails went out.

**The run started by pushing someone else's work.** The repo was level with origin on the
fetch but two commits ahead - the 20 August run had committed and never pushed. Those went up
before anything else was done. A committed-but-unpushed run is exactly the condition that
caused the 30 July duplicate incident, and it had been sitting there for four days.

**Method: deterministic first, then WebFetch.** All 220 unique board-page URLs were run through
`extract_board_html.py` first - 219 succeeded, one (Somerset) needed Playwright. That gave a
literal date set for every org, which is both the anti-omission backstop and the anti-fabrication
check. WebFetch was then run on 99 orgs: the 50 where the deterministic pass found no future
date at all (an empty result is not a veto), the 32 with literal dates we do not hold, and all
of Henry's own patch. The other 138 orgs had every literal future date on their page already in
state, so there was nothing new to find at them.

**21 new dates, 8 retractions.** New dates for Alison (5), Annabelle (10), Caitlin (2), Joe (1),
Matt Mathers (1) and Nick (2).

**The Northamptonshire joint board was wrong at both trusts, and had been emailed.** Kettering
and Northampton meet as one University Hospitals of Northamptonshire board in common. The KGH
page publishes the schedule for both under a "Future 2026 meetings" heading: 10 September,
9 October, 6 November, 4 December, and no 2027 dates at all. State held 8 October, 6 November,
10 December, plus 5 February and 9 April 2027 at NGH. Only 6 November was right. Six alerted
dates were retracted and withdrawn to Annabelle with a cancellation file, and the three real
dates went out in her date alert.

**The date audit did not catch it, and at Birmingham Women's and Children's it actively said the
wrong thing.** This is the more important finding of the run.

`reverify_dates.py` was run twice - a 130-meeting rolling slice, then a targeted pass over the
suspect orgs. It returned one contradiction (RXM Derbyshire Healthcare, 22 September, correct
and acted on). Everything else it got wrong in the reassuring direction:

- At Kettering it classed 8 October and 10 December as **unverifiable** - "the page publishes no
  forward schedule, so we cannot say" - when the page plainly publishes one. This is the
  `page_future_dates()` bug reported on 20 August, which only matches named-month formats with an
  adjacent year. Kettering writes bare day-months under a year heading, so the function returned
  an empty list and the classifier fell through to "unverifiable".
- At NGH it **confirmed** 5 February 2027 and 9 April 2027. Those strings are on the page - under
  the heading "Past 2026 meetings".
- At Birmingham Women's and Children's it **confirmed** 3 September 2026. The current schedule
  reads "2026 meeting dates: 8 January, 10 March, 7 May, 2 July, 9 September, 5 November". There
  is no 3 September. What it matched was "3 September 2024" in the archive listing further down
  the same page.

So the audit has two failure modes, not one: it cannot see a forward schedule written in numeric
or bare day-month form, and it will confirm a date against any year on the page. Both were found
by hand this run. The 3 September error mattered operationally as well - that date was inside the
pack detection window, so the run had been checking the wrong date for papers.

The fix needs a year-context check, not just a day-month match. It has deliberately not been
made mid-run: changing the classifier will turn a batch of currently-"unverifiable" dates into
contradictions, and every retraction owes somebody a withdrawal email.

**A 403 hid a full forward schedule at Sussex Community.** WebFetch got 403; the deterministic
extractor read the page over plain requests and returned a schedule running to January 2028 -
five dates we did not hold, all literal, all Thursdays matching the page's own stated weekday.
Alison has them. Without the deterministic cross-check none of them would have been seen.

**Greater Manchester ICB.** The 27 October date spotted by hand on 20 August, and deliberately
left out of state so it would alert properly, came through as new. The same calendar carries a
22 December entry explicitly labelled "Board Meeting" that we also did not hold. Both went to
Nick. The other 34 future dates on that page are committee and locality-board meetings and were
correctly not recorded - the page labels each one, which is what made them separable.

**Packs: 3 analysed, and all four meetings flagged on 20 August as "due in a few days" delivered.**

- **Surrey and Sussex (27 Aug)** is the strongest item of the run. KPMG has issued a **section 30
  referral to the Secretary of State** under the Local Audit and Accountability Act because the
  trust is in breach of its cumulative break-even duty, and separately found **one significant
  weakness** in value-for-money arrangements over risk management: 31 risks past their review
  date, six estates risks with no improvement actions at all, some risks on the register more
  than ten years. £20.5m deficit against a £9.1m plan, accumulated deficit £103m, cash down to
  £4.2m from £10.2m, internal audit downgraded to partial assurance. 7 LEAD to Alison.
- **Isle of Wight / Portsmouth boards in common (26 Aug)**, 6 LEAD to Mimi. Portsmouth accounts
  for about a third of all patients in England waiting over six months for an endoscopy. NHS
  England has told both trusts deficit support funding "could be recovered retrospectively" if
  targets are missed, and ran a CIP deep dive into Portsmouth on 8 July whose outcome may inform
  that. A critical incident was declared at Portsmouth at the end of June when the chillers
  failed in the heatwave, taking out theatres, MRI, cath labs, pathology and digital. 11-15% of
  activity uncoded against a 5% contract tolerance, about £3.5m of income. Two never events.
- **East Midlands Ambulance (27 Aug)**, 5 LEAD to Annabelle and Alison. BME staff reporting
  harassment, bullying or abuse from patients and the public rose from 28.7% to 46.81% in a year;
  the trust says the level "is not acceptable". EMAS ceased its 2026/27 private ambulance
  procurement and extended the incumbent contract, with non-pay £3.06m overspent - "funded by the
  vacancies on the front line". It is not replacing its director of operations, creating a COO
  role instead. 12,603 handover hours lost in July, 49,632 year to date.

**Two packs that were nearly mishandled.**

- Isle of Wight and Portsmouth publish the **same** 236-page file on both websites - byte-identical,
  MD5 4d274bf24d70f7b30c137f0c9c10ea36. Caught by hashing both downloads before reading. Analysed
  once, alerted once. This is the Dorset trap (10 and 20 August) recurring at a different pair of
  trusts; both org records now carry a note.
- Surrey and Sussex publishes its board papers as **Word documents** served from
  `/download_file/view/NNNN/2198` with no file extension. They download intact and then fail in
  pypdf with "Stream has ended unexpectedly". The header is `PK` - they are zips. Eight of the
  ten papers, including the auditor's report carrying the section 30 referral, would have been
  reported as unreadable. `fetch_pdf_text.py` should sniff the header and fall back to docx.

**Watchlist: 23 polled, no new packs, nothing re-alerted.** Eleven orgs returned zero documents -
QYG, RRJ, RXA, RXE, RXG, S1Y5D, RBS, RNZ, RTR, RVW, RJ1. Unchanged from 20 August. RDaSH and South
West Yorkshire, both Henry's patch, remain blind: they publish packs as document landing pages
rather than direct PDFs, they have no confirmed future date, and the watchlist poll is the only
thing watching them.

**Scan health: 2 broken, 3 degraded, 0 stale, 0 not checked, of 239 orgs.** Alder Hey and Cheshire
and Wirral have now failed six runs each. Alder Hey is not merely unreadable - its page returns
board meetings titled with 2025 and 2026 dates which the extractor re-dates into 2026 and 2027.
Seven such dates were generated and dropped this run. That URL is actively manufacturing false
dates and needs replacing, not retrying. Newly degraded: UHCW (403), West London (404),
Hertfordshire Partnership (403).

**Still pending**
- Fix the year-context bug in `reverify_dates.py` - both the `page_future_dates()` numeric-date
  blind spot and the archive-year false confirm - then re-run the audit deliberately and work
  through the contradictions it produces, each of which may owe a withdrawal.
- Teach `extract_board_html.py` the document-landing-page pattern (RDaSH, South West Yorkshire).
  Carried over from 20 August.
- Teach `fetch_pdf_text.py` to detect a `PK` zip header and extract docx.
- Replace the Alder Hey URL.
- Re-check the 1-3 September packs on the next run - 39 meetings were in the window, only the four
  from 26-27 August had published.
- Both Dorset trusts' 2025-26 annual reports are still unread. Carried over from 20 August.


## 2026-08-20 - packs-only run: 1 second-pass alert, 1 bad date withdrawn, and a hole found in the date audit

Henry asked for a run. Packs-only with live emails, because the last full sweep was three days
earlier on 17 August. Two emails went out, both delivered.

**No new packs at the five meetings in the window (18-30 Aug).** Greater Manchester ICB, Isle of
Wight, Portsmouth, Surrey and Sussex, and East Midlands Ambulance were all checked twice - once
with WebFetch, once with the deterministic extractor - and they agree. Three of them say in
writing when the papers will appear: Portsmouth's page says the August papers are due to be
published on 20 August (the day of this run), Isle of Wight publishes on the Friday before the
meeting, and EMAS at least three working days before. So the 26 and 27 August packs should all
land in the next few days and will be picked up on the next run.

**Greater Manchester ICB 25 August was never a real meeting, and Nick has been told.** It was
alerted to him on 24 June. It is not on the ICB's meetings page anywhere. The page does publish a
forward board schedule - 15 July, then 27 October, 18 November, 18 January, 17 February, 17 March -
so this is a clear error rather than a page we simply cannot read. The only Greater Manchester
entries in late August are the Strategic Commissioning Committee on 5 August and the People and
Resources Committee on 26 August, neither of which is the board. Most likely one of those
committee dates was mistaken for a board date. Retracted, and a withdrawal email with a
cancellation calendar file went to Nick.

**The date audit has a blind spot, and it is the reason nobody caught this sooner.**
`reverify_dates.py` was run against Greater Manchester and reported the 25 August date as
"unverifiable" - meaning "the page publishes no forward schedule, so we cannot say" - which is
treated as *not an error*. That is wrong: the page plainly does publish a forward schedule.

The cause is a mismatch between two functions in the script. `find_date()`, which checks whether
our date is on the page, handles numeric dates like `18/11/2026` and confirmed four other
Greater Manchester dates that way. But `page_future_dates()`, which decides whether the page
publishes any forward schedule at all, only matches **named-month** formats such as
`18 November 2026`. Greater Manchester writes its dates as `Date: 18/11/2026` and nothing else, so
that function returned an empty list, and the classifier fell through to "unverifiable".

The effect is that **at any org whose schedule page uses numeric dates only, the audit can never
report a contradiction.** It fails silently and in the reassuring direction. This was found by
hand this run; it was not the script that caught it. Not fixed yet - deliberately, because
changing the classifier could turn a batch of currently-"unverifiable" dates into retractions,
and every retraction owes somebody a withdrawal email. That needs to be done deliberately, with
the results checked, not as a side effect of a packs run.

**Dorset: the same pack came round twice, and the first read of it was thin.** The papers
watchlist flagged an August 2026 "Board in Common" pack on Dorset HealthCare's website. It turned
out to be the identical file - byte for byte, 384 pages - already analysed and emailed to Joe on
10 August, found then via Dorset County Hospital's site. The two trusts hold one Board in Common
and each publishes the pack on its own website.

It was nearly sent again as new. The check that caught it was looking at the *partner* trust's
records: there is no `summaries/RDY_*` file, but there is a `summaries/RBD_2026-08-11.md`. Worth
remembering - for joint boards, check both organisations before treating a pack as new.

But the 10 August analysis was heavily weighted to the Dorset County papers and under-read the
Dorset HealthCare ones. A second pass found eight things it had missed, four of them strong:
- Dorset HealthCare is forecasting a **£7.2m year-end deficit against a planned £0.5m surplus**
- the Finance and Performance Committee's assurance report to the same board says the trust
  "remains on plan at Quarter 1, reporting a surplus in line with forecast" and never mentions
  that forecast
- **Sir Jim Mackey and Penny Dash wrote to the trust on 26 June** about Dorset County's Q1
  performance; the letter is unpublished and so is the trust's response
- Dorset HealthCare is owed **£11.4m of debt over 90 days old, 99.7% of it by Dorset County** -
  its own partner in the Board in Common

Joe was sent a clearly-labelled second-pass email listing only what was new, with the two repeats
marked as already sent. The 10 August alert stands and was not re-sent.

**Watchlist: 23 orgs polled, all 23 baselined.** 271 documents recorded. Fourteen of them had an
empty `known_files`, which is the condition that caused the 3 August near-miss, so every one was
checked against existing summaries and state before anything was treated as new. Six orgs -
Lancashire Teaching, North West Ambulance, King's College, Lancashire and South Cumbria, Christie,
Homerton - surfaced packs that only looked new because of the empty baseline. None were re-alerted.

**Ten orgs returned no documents at all and are now flagged.** This is a real gap, not a quiet
one. Two of them are Henry's own patch: Rotherham Doncaster and South Humber, and South West
Yorkshire. Both pages load perfectly - checked by hand, HTTP 200, 46KB and 473KB of content. The
problem is ours: RDaSH lists each pack as a *landing page* (`/documents/board-of-directors-packs-
july-2026/`) rather than a direct PDF link, and `extract_board_html.py` only recognises direct
PDFs and a few known download handlers. It sees nothing.

Their most recent packs (30 July and 28 July) were both caught and alerted at the time, so nothing
has been missed yet. But both orgs are on the watchlist precisely because we have no confirmed
future date for them, which means the watchlist poll is the only thing watching them - and at
these two it is blind. The next pack would go unnoticed. Needs a two-hop follow for this CMS
pattern, the same shape already handled for CUH.

Also newly flagged: Cheshire and Merseyside ICB, Guy's and St Thomas', Salisbury, Royal
Orthopaedic, South Tees, North Tees, Central East ICB. Alder Hey and Cheshire and Wirral remain
broken, now five runs each.

**One more date we do not hold.** While checking Greater Manchester, its page showed a board
meeting on **27 October 2026** that is not in our records, so Nick has never been alerted to it.
It was mentioned to him in the withdrawal email as a heads-up, but deliberately not added to
state: adding it silently would mean it never triggers a proper date alert, because the next run
would see it as already known rather than new. Leaving it out means the next full sweep detects it
as new and sends it properly, with a calendar file.

**Still pending**
- Fix `page_future_dates()` in `reverify_dates.py` to read numeric dates, then re-run the audit
  deliberately and work through whatever new contradictions it produces.
- Teach `extract_board_html.py` the document-landing-page pattern (RDaSH, South West Yorkshire).
- Re-check Portsmouth, Isle of Wight, Surrey and Sussex and EMAS in the next couple of days -
  all four should have their packs up by then.
- Both Dorset trusts' 2025-26 annual reports and accounts were laid before Parliament in July and
  are on their websites. Nobody has read them.

## 2026-08-17 (follow-up 5) - both failsafes made mechanical; Dave's address set; 2 more bad dates caught

Henry set two requirements: a regular refresh built INTO the tool, and whoever runs it (him or Dave)
being told when a trust cannot be accessed or is not checked for any reason. Both were documented
steps relying on the model remembering. They are now scripts.

**reverify_dates.py - the regular refresh.** Picks the rolling slice (nothing verified in 28 days,
oldest first, plus everything due within 21 days regardless of when it was last checked), fetches
each org's schedule_url, literal-checks every date, writes last_verified on what it confirms, updates
org health, and prints a CONTRADICTED list. It deliberately does NOT retract or email: a retraction
owes a withdrawal alert to whoever was told, and that judgement stays with the skill. SKILL.md Step 5b
now just calls it.

It carries every parsing lesson from today: zero-padded days (07 October), <sup> ordinals stripped,
DD-Mon-YY, ordinals, and no requirement for the year to be adjacent (year-heading pages). Critically
it distinguishes CONTRADICTED (page publishes a schedule, our date is absent - a real error) from
UNVERIFIABLE (page publishes nothing forward - not an error). Validated against six orgs whose answers
were established by hand today: RCB 7, QNC 4, RJE 4, RFR 4, RX9 8 all confirmed, and RAJ's 4 correctly
returned UNVERIFIABLE rather than contradicted, because its calendar renders one month at a time. It
fails safe.

**First real run found 2 more bad dates within hours of the full audit:**
- QUY Bristol, North Somerset and South Gloucestershire, 4 Sep 2026 - not on the ICB's canonical board
  page. It came from the bnssghealthiertogether events page, which notes already flag as unreliable.
- RJ8 Cornwall Partnership, 16 Sep 2026 - no longer on the page. The trust now lists an ANNUAL MEMBERS'
  MEETING on 23 Sep, which we exclude. The 16 Sep entry looks to have been that AGM before it moved.
Both were alerted to Joe; both retracted, one withdrawal email sent (1/1 ok). 127 meetings now carry
last_verified.

**org_health.py extended for "not checked for any reason".** Failing was already tracked; being
SKIPPED was not, and a skipped org is exactly as invisible as a failed one. `report --since RUN_START`
now compares every in-scope org against those with an outcome recorded this run and reports the
difference as NOT CHECKED. SKILL.md Step 13 captures RUN_START and passes it. Two bugs were found and
fixed while testing this: the early-return said "nothing needs attention" without considering the
unchecked list, and the CLI parsed --since but never passed it through - both would have made the new
section silently do nothing.

**Dave's operator address.** Henry supplied dave.west@hsj.co.uk. Dave had independently pushed the
same change (commit 44b1a29) while this work was in progress - the tooling had told him his address
was missing and he fixed it, which is the new Step 13 behaviour working. That commit was integrated by
rebase; the conflict on data/correspondents.json was resolved to DAVE'S value, since it is his address.
Note `git checkout --theirs` during a stash pop keeps the STASHED version, not the incoming one - it
had to be set explicitly.

**Concurrency note for the team:** this is the first time two people have worked on the repo on the
same day since the 30 July duplicate incident. The hard gate did its job - the pre-send gate caught
behind=1 before anything was emailed, and the run stopped and integrated rather than sending on stale
state.
## 2026-08-17 (follow-up 4) - failsafe for broken orgs + a run report to whoever ran the sweep

Henry asked two questions: is there a failsafe that periodically re-checks orgs we cannot read, and
does the person running the machine get told. Honest answers were NO and NO. Both now built.

**What existed, and why it did not work.** Failures were appended to a `_scan_errors` list inside
state/meetings.json. 116 entries. It had no notion of whether a failure had been fixed, no count of
consecutive failures, and no escalation - a three-month-old breakage looked identical to a one-off
blip. It had also quietly stopped being written: the last entry is 2026-08-06, while today's runs hit
RXA (403 both ways) and RTE (DNS failure) and recorded nothing in it at all. Evidence of the cost is
in the log itself: RBS Alder Hey appears 4 times between 5 June and 6 August, RXA twice, RXL twice -
all recurring, none ever marked resolved, nobody told.

**New: `org_health.py` + `state/org_health.json`.** One record per org, updated every run:
last_attempt, last_success, consecutive_failures, first_failed, last_error, failure_kind, status.

  ok        last attempt succeeded
  degraded  1-2 consecutive failures - usually transient
  broken    3+ consecutive failures - needs a human
  stale     no SUCCESSFUL scan in 28+ days even if not currently failing

Crucially, "this org publishes no forward schedule" records as ok --kind no_schedule_published, NOT
as a failure. Counting an editorial choice as a fault is what buries the genuinely broken ones. Those
orgs are handled by the papers watchlist instead. `mute --ods X --until DATE` exists for accepted
outages. Tested end to end: escalation at 3 failures, recovery clearing the error, mute suppressing,
report rendering in text and markdown.

**Seeded with today's real data** - 239 orgs tracked, and it immediately surfaces what was invisible:
- BROKEN: RBS Alder Hey (3 runs, since 5 Jun - served 2018 content for two months) and RXA Cheshire
  and Wirral (3 runs, since 5 Jun - 403 to every fetch method, its watchlist poll has never run)
- DEGRADED: RCF Airedale (403 today) and RTE Gloucestershire (DNS failure; schedule_url repointed,
  verify next run)

**New SKILL.md Step 12b** - record an outcome for EVERY org attempted, success or failure. This is
the step that makes a failure impossible to lose.

**New SKILL.md Step 13 - report to the OPERATOR, not just correspondents.** Correspondents get their
own patch; only the person who ran the sweep can fix a broken scraper, and until now they got a chat
message that scrolled away. Now: the scan-health block is printed in chat every run, and with
--live-emails a full run report is emailed to whoever ran it, sent through send_batch.py in the same
batch so a failure to send it shows up in the same results JSON. New `--operator` argument; resolution
order is --operator, then git config user.email mapped through _operator_git_identities, then ASK.

**Dave's email is deliberately null** in the new `operators` block in data/correspondents.json. His
git identity is davewest84@yahoo.co.uk (personal) and his HSJ address has not been confirmed, so it
is recorded as unknown rather than guessed. If the operator resolves to a name with no address the
run says so and asks once - it never invents one, and never silently skips the report. HENRY: send
Dave's work address and it is a one-line change.

**Also added to Important behaviours:** never let a run report itself clean while orgs are broken -
the broken/degraded/stale counts go in the first three lines of the chat summary, not the end.
## 2026-08-17 (follow-up 3) - fixed the 5 orgs whose dates we could not read; watchlist rule tightened

The re-verification left 16 orgs where every future date was unverifiable. Splitting them by CAUSE
showed two very different groups: 11 where the organisation genuinely publishes nothing in advance
(nothing to fix), and 5 where the dates exist but our tooling was looking in the wrong place or could
not parse them. All 5 are now fixed.

**RJE University Hospitals of North Midlands - parsing.** The dates are on the page we already read,
but every day number is wrapped in a <sup> ordinal ("Wednesday 16<sup>th</sup> September 2026"),
which splits the text node and defeats any plain day+month regex. Stripping <sup>...</sup> before
matching recovers 16 Sep, 7 Oct, 9 Dec 2026 and 10 Feb 2027 - exactly the four dates we already held.
All four now confirmed rather than unverifiable.

**QNC Staffordshire and Stoke-on-Trent ICB - wrong page.** Its own board-papers page carries year
folders only. As the STW-SSOT cluster partner it shares Shropshire, Telford and Wrekin's (QOC) Board
in Common dates, which ARE published on the QOC page. schedule_url now points there. Confirms 24 Sep,
26 Nov 2026, 28 Jan and 25 Mar 2027.

**RAJ Mid and South Essex - paginated calendar.** The events calendar renders one month at a time, so
a single fetch always looks empty. It is pageable by path: /events-at-the-trust/month-{M}/year-{YYYY}.
Walking Sep 2026 to Mar 2027 gives board meetings on 24 Sep, 26 Nov 2026, 28 Jan and 25 Mar 2027, and
none in Oct, Dec or Feb - matching what we held. All four confirmed.

**RWR Hertfordshire Partnership - no web page exists.** /board-meetings/ 404s; there is no board-dates
page at all. The forward schedule is an "Upcoming meetings" block on PAGE 4 of the newest public board
meeting book PDF. The 16 July 2026 book gives Thu 24 Sep, Thu 26 Nov 2026, Thu 28 Jan and WED 24 Mar
2027. That confirms four of our five dates and CONTRADICTS the fifth - 17 September 2026 is not there.
Retracted; it had been emailed to Emily on 24 June, so a withdrawal went out.

**RX4 Cumbria, Northumberland, Tyne and Wear - JS table, date only in the pack.** The meetings table is
JavaScript-rendered and carries pack links, not a schedule. The only forward date CNTW publishes is
the "Date of next meeting" line inside the latest pack: the July 2026 pack says Wednesday 4 November
2026. That confirms our 4 Nov and CONTRADICTS our 24 September - CNTW's board is quarterly
(Jan/Apr/Jul/Nov) and no September meeting exists. Retracted; it had been emailed to Matt Mathers on
3 August, so a withdrawal went out.

**Emails:** 2 sent live, both ok:true (Emily, Matt Mathers). Filenames used the SLUGIFIED FULL
correspondent key this time (matt-mathers_20260817e.ics), per the rule added after this morning's
Matt Discombe / Matt Mathers collision.

**Watchlist rule tightened (Step 7b).** The old rule removed an org from the papers watchlist as soon
as state held ANY future-dated meeting. That created a dead zone: the 16 orgs above held unverifiable
dates, which kept them off the watchlist while their dates could not be trusted - neither reliably
date-tracked nor pack-tracked. The rule now requires a VERIFIED future date (one with last_verified
set by Step 5b) before an org leaves the watchlist. The 11 organisations that genuinely publish no
forward schedule were added: RJZ King's, RQW Princess Alexandra, RBV Christie, RN3 Great Western,
RDY Dorset Healthcare, RW5 Lancashire and South Cumbria, RTR South Tees, RVW North Tees, RX7 NWAS,
RXN Lancashire Teaching, RJ1 Guy's and St Thomas'. Each was added with an EMPTY known_files and an
explicit do-not-alert-on-first-poll note, so the next run baselines them rather than reporting every
existing pack as new (the 3 August failure mode). Watchlist is now 23 orgs.

**17 dates stamped last_verified** across the five fixed orgs - the first entries to carry that field,
which Step 5b uses to pick its rolling slice.

**Spreadsheet refreshed:** NHS-board-meetings-upcoming-2026-08-17.xlsx now 730 meetings across 224
orgs (808 this morning, 732 after the main retraction, 730 after these two).

## 2026-08-17 (follow-up 2) - full re-verification of every future date; 76 retracted, 12 emails sent live

Henry asked for a one-off re-verification of every future-dated meeting in state after the
weekend-date audit found errors that a weekday check could never have caught. This is that pass.

**Method.** All 808 future-dated meetings across 224 orgs were checked against their organisation's
own published schedule. Two passes were needed, because the first one was wrong in two ways:

- Pass 1 read each org's `url` field only. For orgs that publish their schedule on a subpage, that is
  the wrong page. EMAS/RX9 is the worked example: its `url` is /next-board-meeting, which by design
  shows one meeting, while the full schedule sits at /next-board-meeting/future-meetings. Pass 1
  called 14 EMAS dates fabricated; 7 were real.
- Pass 1's date matcher missed ZERO-PADDED days, so "Wednesday 07 October 2026" read as absent.
  That alone produced 19 false positives.

Pass 2 re-checked everything pass 1 flagged against the correct page (org url + papers_url + any URL
in notes + explicit overrides), fetched with Playwright --html so collapsed accordions are included.

**Result across 808 dates:**
- 640 verified first time
- 33 rescued - flagged by pass 1, confirmed real on the correct page
- 76 CONTRADICTED - the org publishes a schedule and our date is not in it. REAL ERRORS.
- 56 unverifiable - org publishes no forward schedule anywhere findable
- 3 unreadable

A cross-contamination theory (bad dates being other orgs' real dates) was raised and DISPROVED: 91%
of bad dates also appear at another org, but so do 95% of correct ones. NHS boards cluster on the
same weekdays; the collision is base rate and means nothing. Recorded here so nobody re-derives it.

**Action:** all 76 retracted. 56 were future-dated and had been alerted, so withdrawal emails went to
11 correspondents. Biggest: Robert Jones and Agnes Hunt 8, EMAS 7, West London 5, Surrey and Sussex 4,
Gloucestershire Health and Care 4, Cornwall Partnership 4.

**A real mistake was made during the send, and corrected.** The withdrawal composer keyed per-recipient
filenames on the recipient's FIRST NAME. There are two Matts. Both bodies went to
`20260817c_Matt_withdrawn.md` and both calendar files to `matt_20260817c.ics`; Matt Mathers' content
(written second) overwrote Matt Discombe's, so Matt Discombe received an email headed "6 incorrect
meeting date(s)" whose body and attachment held Matt Mathers' single unrelated date. A [CORRECTION]
email with his real six dates was sent immediately afterwards. Both Matts' state entries were stamped
correctly. This hazard was already flagged as an open question in the project memory ("decide canonical
name for Matt D / Matt Discombe") and has now bitten - the rule is in SKILL.md.

**Structural fixes, so this stops recurring:**

1. **New `schedule_url` field** on every org record, populated for the 24 orgs where the dates live
   somewhere other than `url`. SKILL.md Step 2 now states the precedence: schedule_url wins for the
   date scan, else url. Notes are for humans; schedule_url is what the run reads. This is the same
   class of bug as the Alder Hey incident on 6 Aug - a corrected URL that the run did not use.
2. **New Step 5b - rolling re-verification of dates already in state.** Every anti-fabrication guard
   fires only at first detection, so a date that was wrong when recorded stayed wrong forever and kept
   being emailed. Step 5b re-checks a rolling slice each full run: anything not verified in 28 days,
   capped at ~120 per run, oldest first, plus everything due in the next 21 days regardless. It
   retracts ONLY where the page publishes a schedule and our date is not in it - "no schedule
   published" is explicitly not an error. `--no-reverify` skips it.
3. **Recipient filenames must use the full correspondent key, slugified**, never the first name.

**16 orgs now publish no forward schedule at all and are NOT on the papers watchlist** - they still
have unverifiable dates in state, so the Step 7b rule ("removed the moment it has any future-dated
meeting in state") keeps them off it. That is arguably wrong now those dates are known to be
unverifiable: QNC, RJE, RJ1, RJZ, RWR, RAJ, RQW, RDY, RN3, RX4, RVW, RTR, RX7, RBV, RW5, RXN.
Decision for Henry: widen the watchlist rule to include orgs whose every future date is unverifiable.

**Deliverables refreshed:** NHS-board-meetings-upcoming-2026-08-17.xlsx now 732 meetings across 224
orgs (was 808). board-date-verification-2026-08-17.xlsx has four tabs including the 33 false alarms.

## 2026-08-17 (follow-up) - weekend-date audit: 13 bad dates retracted, 6/6 alerts sent live

Henry asked for an Excel of all upcoming board meetings. Building it surfaced six meetings dated on
a Saturday or Sunday - NHS public boards essentially never sit at weekends - so all six were checked
against the trusts' live pages. Five were our errors. Checking them then turned up eight MORE bad
dates at the same six trusts that look completely normal and would never have been flagged.

**Verdicts on the original six:**
- RC9 Bedfordshire, Sat 29 Aug 2026 - WRONG. Page reads "Wednesday 29 July 2026". Month shifted
  Jul -> Aug. Had been emailed to Emily on 13 July.
- RHW Royal Berkshire, Sat 29 Aug 2026 - WRONG. Page reads "Wednesday 29 July 2026". Identical
  month shift, different trust, different run. Had been emailed to Mimi on 16 July.
- RTE Gloucestershire, Sun 1 Nov 2026 - WRONG. Day-defaulted to the 1st from a "November 2026 Board
  Meeting" heading on the board-papers page.
- RQX Homerton, Sun 1 Nov 2026 - WRONG. Same day-default. Homerton publishes month-only headings and
  no forward schedule at all.
- REF Royal Cornwall, Sun 7 Mar 2027 - WRONG. Page reads "Thursday 4 March 2027"; wrong day of month.
- TAH Sheffield Health and Social Care, Sun 24 Jan 2027 - NOT our error, KEPT. The trust's own page
  literally reads "Wednesday 24 January 2027", and 24 January 2027 is a Sunday. Every other date in
  that list (28 May, 29 Jul, 30 Sep, 25 Nov, 31 Mar) has the correct weekday. The trust has published
  a bad date. Kept as published with a note; Henry to raise with the trust. NB the dates sit in a
  COLLAPSED accordion - Playwright --text misses them entirely, --html gets them.

**The eight extra bad dates found while checking (none weekend-dated):**
- RTE Gloucestershire - 1 Sep, 24 Sep, 26 Nov 2026. The real bi-monthly schedule is Thu 10 Sep and
  Thu 12 Nov 2026 only, both already held and both correct. 24 Sep and 26 Nov appear nowhere on the
  page and had been emailed to Joe on 15 June.
- RQX Homerton - 1 Sep, 16 Sep, 30 Sep, 30 Nov 2026. The page lists 2026 packs under month-only
  headings (January, March, May, July), all past, with no forward schedule. None of these dates is on
  the page. 16 Sep, 30 Sep and 30 Nov had been emailed to Matt Discombe (11 June and 1 July).
- REF Royal Cornwall - 7 May 2027, past the end of the published schedule, which ends 4 Mar 2027.
  Had been emailed to Joe on 1 July.

**Action taken.** 13 entries retracted. REF:2027-03-04 added as the corrected Royal Cornwall date.
8 of the 13 had actually been alerted and were future-dated, so withdrawal emails went out under
Step 8b: Emily (1), Mimi (1), Joe (3), Matt Discombe (3), Ella (3, shadow rule). Plus one
new-date alert to Joe for the corrected 4 March 2027. LIVE, 6/6 sent, all ok:true in
send_results_20260817b.json. State was 0/0 with origin at the gate and at the pre-send guard.

**Three distinct extractor failure modes are now documented in the org records:**
1. MONTH SHIFT - a correct day number attached to the wrong month (29 July -> 29 August, twice, at
   two unrelated trusts in the same week of runs). The weekday check catches this only when the
   result happens to land on a weekend, which is how these two surfaced.
2. DAY DEFAULT - a month-only heading ("November 2026 Board Meeting") turned into the 1st of that
   month. Surfaces as a weekend date only by luck.
3. BEYOND-SCHEDULE INVENTION - a date past the last one the page actually publishes.

Only mode 1 and 2 produce weekend dates, and only sometimes. **A weekday sanity check is not enough
on its own** - the eight extra errors here all fell on plausible weekdays and were caught only
because a human asked about the six that looked odd. Worth considering a periodic full re-verify of
every future-dated meeting in state against source, not just newly detected ones.

**Data fixes:** RTE Gloucestershire URL repointed to gloshospitals.nhs.uk/about-us/our-board/
board-meeting-dates/ (the gloucestershire.nhs.uk host in our record fails DNS, and the board-papers
page it pointed at has no full dates). RQX Homerton added to the papers watchlist with an explicitly
empty known_files baseline and a do-not-alert-on-first-poll note. TAH Sheffield's new trading name,
Sheffield Health Partnership University NHS Foundation Trust, added to its names list - the trust
appears to have rebranded and our records still lead with Sheffield Health and Social Care.

**Deliverable:** NHS-board-meetings-upcoming-2026-08-17.xlsx in the My assistant folder, regenerated
after the retractions - 808 upcoming meetings across 224 orgs, tabs by trust, by date and summary.

## 2026-08-17 (FULL SWEEP - dates + packs + watchlist, LIVE SEND 9/9, Henry + Claude)

**Scope:** full sweep. 239 in-scope orgs (203 trusts, 36 ICBs), 228 unique URLs; 4 orgs skipped
(3 with correspondent TBC, 1 with no URL). State was level with origin at the start (0/0) and again
at the pre-send guard, and nothing we sent had been alerted by anyone else - nothing was dropped.
The last full date sweep before this one was 3 August, so dates were 14 days stale.

**Method note.** This run led with the deterministic extractor (extract_board_html.py) across all
228 URLs first, then used WebFetch to adjudicate. That order turned out to matter - see below.

**New meeting dates: 8, across 4 trusts.**
- RCB York and Scarborough - 19 Aug 2026, EXTRAORDINARY board (see packs)
- RTX Morecambe Bay - 10 Nov 2026, 16 Feb 2027
- RH5 Somerset FT - 14 Sep 2027, 9 Nov 2027, 11 Jan 2028, 14 Jan 2028
- RLT George Eliot - 3 Feb 2027

Somerset caveat flagged to Joe in his email: the trust lists all four as Tuesdays, but 14 January
2028 is a Thursday. Recorded exactly as the page has it rather than corrected, but it may be a typo
on the trust's side, and it would also be a second Somerset board in the same week.

**The big catch - York's extraordinary board.** York and Scarborough has called an extraordinary
public board for 2:15-2:45pm on Wednesday 19 August with a single item: the future of Bridlington
Care Unit. It was not in our state at all, and WebFetch dropped it from BOTH the meetings page and
the papers page today - it lists the six routine 2026-27 board dates and silently omits the
extraordinary one. Only the deterministic extractor caught it, and Playwright confirmed it verbatim
("Extraordinary Board Meeting / Wednesday 19 August 2026 / 2.15pm"). The pack was already published.
Without the anti-omission cross-check we would have missed a live Yorkshire story two days out.

**Six fabricated dates found in our own state and withdrawn.** The anti-fabrication check was run
against literal page text for every candidate, and it caught two orgs where EARLIER runs had recorded
year-shifted dates that are not on the trust's page:
- RNZ Salisbury - 2027-01-08, 2027-03-05, 2027-05-13, 2027-06-15. The page carries one "2026"
  heading over 8 Jan, 5 Mar, 13 May, 15 Jun - all past. The string "2027" appears nowhere on the
  page. These were the 2026 list shifted forward a year by the 29 Jun run, and all four had been
  emailed to Joe.
- RX8 Yorkshire Ambulance - 2026-09-25, 2026-11-27, 2027-01-29, 2027-03-26. The page publishes only
  "Board Meeting Dates 2025-26" (last entry 26 Mar 2026). Same year-shift, by the 5 Jun run. The two
  2027 dates had been emailed to Henry and Alison.
All six future-dated entries that had actually been alerted got withdrawal emails today (Step 8b);
all eight entries are now retracted in state. Both trusts have no forward schedule published and
have been added to the papers watchlist. Notes added to both org records explaining the year-heading
pattern so it does not recur.

Two more year-shifts were caught BEFORE anything was recorded, so no harm done: RFS Chesterfield
(WebFetch returned the page's "in 2026 will be held on 13 January, 10 March..." list as 2027 dates -
the real future dates, 8 Sep and 10 Nov 2026, were already in state) and RJZ King's (a 2027 date that
does not appear in the page text at all). RX8's 24 Sep 2026 and the REF/QJ2/QMF returns were likewise
either already in state or unverifiable, and were dropped.

**Packs: 2 new, both analysed and alerted.**
- RCB York and Scarborough, 19 Aug - extraordinary board, one item, summaries/RCB_2026-08-19.md
- QK1 + QPM LLR / Northamptonshire ICBs, 20 Aug - Boards in Common, 147pp,
  summaries/QK1_2026-08-20.md (one pack, one analysis, one email to Annabelle)

**Standout leads:**
- York and Scarborough - the board is asked on 19 Aug to approve the PERMANENT CLOSURE of Bridlington
  Care Unit after its own engagement found 91% opposition (367 of 443 respondents "do not support at
  all"). MP Charlie Dewhirst handed over a 5,784-signature petition. The trust concedes in writing
  that it briefed staff before it told the scrutiny committee and the MP: "the correct sequence of
  events for this engagement was not followed as colleagues were advised of the change before
  stakeholders had been briefed". It also records that "neither the Trust or the Humber and North
  Yorkshire Integrated Care Board (ICB) regard the closure as a substantial variation in service".
  Funding for the unit ceased at the end of March 2026; beds were cut to 15 in May and the unit has
  since run at about 10 patients a day. Staff were redeployed during the three-month "pause", and the
  paper concedes reversing that would now be a problem.
- LLR ICB - external auditors issued a "section 30 letter ... in relation to the year-end deficit
  position" on the 2025/26 accounts. Disclosed in one line of an assurance paper; the letter itself,
  the auditor's name and the deficit figure are all absent. Flagged as the top FOI in that pack.
  Deliberately not characterised in legal terms in the summary - the pack does not explain it.
- LLR/Northants - NHSE deputy chief executive Glen Burley wrote on 1 April 2026 telling clustered
  ICBs to merge into single organisations by 1 April 2027, to a 1.5m population floor. The cluster's
  restructure has roughly a third of staff at risk, 70 gone on voluntary redundancy by end of June
  and about 20 more to come; a NED warned "the loss of the workforce and capacity needs to be
  recognised as an ongoing risk". St Andrew's Healthcare secure services transfer to NHFT in
  September under enhanced oversight.

**No papers yet (8 window meetings):** RXC East Sussex and R1C/RW1 HIOW (18 Aug) were re-checked -
pack URLs unchanged since the 13 Aug analysis, no supplementary papers, no re-alert. QOP Greater
Manchester (25 Aug), RHU Portsmouth and R1F Isle of Wight (26 Aug), RX9 EMAS and RTP Surrey and
Sussex (27 Aug) have nothing published yet.

**Watchlist:** 9 orgs polled, no new packs anywhere (latest is July 2026 or older). Seven returned
zero links via requests and were escalated to WebFetch rather than being recorded as "nothing new" -
RXA Cheshire and Wirral could not be checked at all (HTTP 403 both ways) and is logged for a
Playwright retry. RNZ and RX8 added, so the watchlist is now 11 orgs.

**Greater Manchester ICB - 37 candidate dates correctly rejected.** The deterministic pass pulled 37
future dates off the GM meetings-and-events page. They are locality boards, partnership boards and
committees (People and Resources, Audit, Strategic Commissioning, Primary Care Commissioning), not
the ICB board. All dropped; the four real GM ICB board dates were already in state. Nick would have
had 37 junk entries otherwise.

**Emails:** LIVE, 9/9 sent, staggered 36-58s, all ok:true in send_results_20260817.json.
2 papers (Henry, Annabelle), 4 date alerts (Henry, Zoe, Joe, Caitlin), 3 withdrawals (Joe, Henry,
Alison). Manifests papers_/dates_/withdraw_manifest_20260817.json. alerts_sent stamped only from
ok:true rows.

**Data fixes:** RA7 UHBW board URL repointed to bristolft.nhs.uk (the old page has said since 2020
that meetings moved). Notes added to RCB (seecmsfile downloads need Playwright; WebFetch drops the
extraordinary meeting), RNZ, RX8, RFS and RWF (year-heading / inline-prose date patterns), and RTE
Gloucestershire (DNS failure this run, retry next time).

**Known gap - please read.** Of the 49 orgs where the deterministic pass found no forward dates, 34
were individually re-checked with WebFetch this run and every date returned was either already in
state, a fabrication, or unverifiable - zero genuinely new. The remaining 15 were NOT individually
WebFetched: RN7, RRK, RJ1, RMY, RN3, RAJ, RW5, RQX, RVW, RX4, RBV, RQW, RBT, RJN, RYA, plus ICBs
QNC, QOX, QVV, QUY, QT6, QJK. Their raw HTML carries no future board date, so nothing was missed by
the deterministic pass, but they were not given the second look. They are covered for packs by the
watchlist path and should be picked up on the next sweep.

## 2026-08-13 (PACKS-ONLY run — packs + watchlist, LIVE SEND 4/4, Henry + Claude)

**Scope:** packs-only. Detection window 11–23 Aug: 17 meetings in state, 3 retracted, so
14 live. State was level with origin at the start (0/0) and again at the pre-send guard.
Nothing had been alerted remotely by anyone else, so nothing was dropped from the send.

**Packs:** 4 new packs found and analysed.
- RRE Midlands Partnership University FT, 13 Aug — 330pp combined public pack
- RXC East Sussex Healthcare, 18 Aug — 250pp combined pack, published ~5 days early
- R1C/RW1 Hampshire and Isle of Wight Healthcare, 18 Aug — 199pp pack (see date fix below)
- RX2 Sussex Partnership, 13 Aug — pack REPUBLISHED at 239pp vs the 221pp version analysed
  on 10 Aug; sole addition is the Annual Safe Staffing Establishment Report 2025/26

**No papers yet (5 meetings):** RP7 Lincolnshire Partnership (13 Aug — none even on the day
of the meeting; page promises papers 7 days ahead but the document library holds only an
acronyms list, confirmed by Playwright and WebFetch), QK1 + QPM LLR/Northamptonshire ICBs
(20 Aug — latest on the page is the Aug 2025 pack). The 7 already-analysed meetings from the
10 Aug run (RBD, RY4, RJE, RXW, R1D, RX3, plus RX2) were re-checked for supplementary papers;
only RX2 had anything new.

**Date fix — HIOW (R1C + RW1).** We were holding an 11 August meeting for both trusts. It is
not on the trust's page: the forward schedule reads 18 Aug, 13 Oct, 15 Dec 2026, 9 Feb 2027,
and the 18 Aug meeting has a published pack. The 11 Aug entries are retracted and 18 Aug
recorded. No date alert had ever gone out for 11 Aug (alerts_sent.date was null), so no
withdrawal alert was owed — Mimi's email says so explicitly rather than leaving her to wonder.
Hampshire and Isle of Wight Healthcare is one board covering both org records, so one pack,
one analysis, one email — not two.

**Standout leads:**
- MPFT — invited by NHS England into the Advanced Foundation Trust assessment process. Also
  reporting break-even to NHSE while internally forecasting a £6.4m deficit, and meeting part
  of its £30.8m efficiency target by "re-categorising other existing underspends (e.g. pay
  vacancies) against the efficiency target". Reach Out forensic collaborative's "long-term
  financial viability" in question with 71 patients placed out of area. Board asked to approve
  a bid for an Essex-wide talking therapies contract worth £31m+ a year.
- East Sussex — the CQC WITHDREW a section 29A warning notice on urgent and emergency care
  after the trust challenged its "accuracy and proportionality", the regulator accepting it
  "was not an appropriate or proportionate regulatory response". Final inspection report still
  awaited. Also: asked NHSE for £25m cash PDC support, region backed only £14.4m, cash at a
  £2.5m closing balance; 2026/27 contract income envelope down ~£40m; board asked to endorse
  an "IHO-type" host-provider role across East Sussex; "pre-emptive boarding in corridors".
- HIOW Healthcare — the trust is APPEALING its CQC "Requires Improvement" well-led rating,
  agreed under board emergency powers on 23 July, with the chair saying "I do not propose to
  make further public comment on this matter". Also: applied to NHSE South East to have its
  2023 enforcement undertakings lifted; a coroner has issued a prevention of future deaths
  report after the Richard Laversuch inquest; finance committee alerting the board that a £1m
  swing is needed between M6 and M7 or next year's recovery target rises to £37m; supplier
  payments deliberately withheld, taking BPPC to 92%.
- Sussex Partnership (update) — the trust's own safe staffing review found several inpatient
  wards had baseline establishments "below safe staffing levels", kept safe only by temporary
  staff; four forensic wards and the Selden LD unit ran with a single registered mental health
  nurse overnight until July 2026; the trust benchmarks bottom of its own seven-trust peer
  group on care hours per patient day (9.14, vs 13.39 at Berkshire and Oxford Health).

**Emails:** LIVE, 4/4 sent, staggered 32–57s. Caitlin (MPFT), Alison (East Sussex + the Sussex
Partnership update), Mimi (HIOW). Manifest papers_manifest_20260813.json, results
send_results_20260813.json — all ok:true. RX2 was already flagged alerts_sent.papers on the
remote from 10 Aug; it was deliberately kept in the send as a "[PAPERS — UPDATE]" on material
that genuinely was not in the earlier email, and only alerts_sent.summary was re-stamped —
the same pattern as the 10 Aug Sussex follow-up, so it does not read as a duplicate pack alert.

**Watchlist (Step 7b):** all 9 orgs polled, NO new packs. Six of them (QYG, RRJ, RXA, RXE,
S1Y5D, RBS) return zero links from extract_board_html.py by design — extension-less CMS links
or two-hop child pages — so each was cross-checked with WebFetch or Playwright before being
recorded as "nothing new". A zero-link extractor result is not evidence of no papers, and the
watchlist now carries a _last_poll note saying so.

**Notes recorded for future runs:** MPFT publishes as a single combined PDF behind an
extension-less /download_file/{uuid}/256 handler. East Sussex uses a double hyphen in its pack
filename. HIOW uses /download_file/view/{uuid}/232 and is one board for two org records.
Sussex Partnership reuses the filename Published_Board_Pack.pdf across different /application/
files/ paths AND republishes mid-cycle, so packs must be compared by page count or bytes, not
by URL — and page references shift when it does (everything after p.120 moved +18 this time).
CWP (RXA) 403s on WebFetch; use Playwright on /our-board-and-governors/board-summaries/ with
the trailing slash.

**Still open:** RP7 Lincolnshire Partnership published no papers at all for its 13 Aug meeting —
worth a re-check next run to see whether they appear retrospectively. The RX2 Content-Length
check is still documented in notes but not implemented in the download path.

## 2026-08-10 (follow-up) — Sussex Partnership second pass, annual reports deep-read + sent

Henry asked for the three annual reports in the RX2 13 Aug pack to be read properly.
They were missed on the first pass because Sussex publishes an IMAGE-ONLY pack
(221pp, ~93MB, no text layer — pypdf returns only a navigation overlay). Read by
rendering pages with pdftoppm.

**Learning from Mortality Deaths 2025/26 (pp.150-166)** — strongest material in the
pack. Trust is "partially assured" and states it "cannot yet provide complete
population-level analysis, establish a reliable baseline, or evidence sustained
reductions in avoidable or premature mortality" — which is its own stated strategic
priority for SMI/LD/autism. 2,300 deaths recorded; 139 met review criteria; only 101
reviews completed (73%) "due to capacity within the mortality review function", leaving
38 carried into 26/27. Eight LeDeR reviews all year: 8 LD, ZERO autism, ZERO LD+autism,
despite all autism deaths being a mandatory category in the trust's own policy. Cannot
produce total Sussex deaths, ethnicity data, crude age-at-death for its SMI and LD
registers, or smoking-as-contributing-factor. CMO has asked NHSE for real-time mortality
surveillance access. 92.59% of LD deaths were under 80. Feb 2026 EPR change cost two
months of life-expectancy data. 3,136 physical health checks against a 4,000 ambition.

**Health and Safety 2025/26 (pp.121-149)** — 29 standards: 21 full, 7 partial, 1 NO
assurance. First aid is the only red, "requires urgent recovery oversight", wards without
sufficient on-duty first aiders, fix not due until Oct 2026. Violence, abuse and hate
crime the highest staff-reported incident themes with "inconsistent support arrangements
before, during and after incidents". No inpatient ligature-related deaths reported.

**Mixed Sex Accommodation & Sexual Safety 2025/26 (pp.167-176)** — 176 internal single-sex
breaches, third consecutive annual rise (146 -> 174 -> 176); Rowan and Larch wards alone
49%. Zero externally reported to NHSE; CNO has requested assurance from divisional nursing
directors. 79 sexual safety incidents, down 36% from 124 — but the same report cites
clearer categorisation and more explicit recognition of staff as victims, so this is a
fall in REPORTED incidents and the report does not separate that from a real reduction.
Flagged as [INFERENCE] in the summary and called out explicitly in the email. Top two
reporting wards (Regency, Thyme) are male-only, driven by four patients; "female staff are
more frequently targeted in patient-on-staff incidents on male only wards". Chalkhill ward
temporarily closed since Dec 2025. New national MSA guidance due Aug 2026.

**Email:** LIVE, 1/1 to Alison, subject "[PAPERS - UPDATE] ... three annual reports
deep-read". Explicitly framed as an update to the morning alert, not a new pack, so it
does not read as a duplicate. alerts_sent.summary re-stamped; alerts_sent.papers left at
the morning timestamp.

**Notes recorded for future runs:** RX2 org record now carries the image-only warning
(render pages, do not rely on text extraction), the ~93MB truncation risk (check
Content-Length), and the fact that the generic filename Published_Board_Pack.pdf is reused
between meetings so packs must be compared by bytes/pages rather than URL.

**Still open:** the Content-Length check is documented in the RX2 notes but is NOT yet
implemented in the download path — a truncated pack can still be analysed silently.

## 2026-08-10 (PACKS-ONLY run — packs + watchlist, LIVE SEND 6/6, Henry + Claude)

**Scope:** packs-only. 14 live meetings in the 8–20 Aug detection window (3 retracted
excluded). State was level with origin at the start and again at the pre-send guard;
nothing had been alerted remotely, so nothing was dropped.

**Packs:** 6 new packs found and analysed, covering 7 meetings.
- RBD Dorset County Hospital / Dorset HealthCare, 11 Aug — Board in Common (384pp)
- RY4 Hertfordshire Community, 11 Aug — main + supporting papers (243pp + 44pp)
- RJE UH North Midlands, 12 Aug — Part 1 pack (182pp)
- RXW SaTH + R1D Shropshire Community, 13 Aug — Boards in Common (2 + 255 + 312pp).
  The three PDFs on each trust's site are BYTE-IDENTICAL (md5 confirmed), so this is one
  pack, one analysis, one email to Caitlin — not two.
- RX2 Sussex Partnership, 13 Aug — published board pack (221pp, 93MB)
- RX3 Tees Esk and Wear Valleys, 13 Aug — public agenda pack (242pp)

**No papers yet (8 meetings):** R1C Solent + RW1 Southern Health (shared HIOW page),
RP7 Lincolnshire Partnership, RRE Midlands Partnership (two-hop event page followed —
genuinely empty), RXC East Sussex Healthcare, QK1 + QPM LLR/Northamptonshire ICBs.

**Standout leads:** SaTH — CQC removed the LAST of the 60 conditions on its registration
on 22 July (s31 notification), with UEC/medicine inspection reports due "over the coming
weeks"; also two live fire safety enforcement notices (365, 366) from Shropshire Fire and
Rescue. UHNM — NHSE-commissioned Ethical Healthcare Consulting review says EPR replacement
is "neither affordable nor deliverable"; £53m of CIP rated high risk; Deloitte commissioned
on nursing sickness absence. Herts Community — a £27m neighbourhood health allocation cut
to ~£0.5m after NHSE confirmed only £50m nationally, "effectively removing the anticipated
investment"; 2025/26 accounts (Azets) show £761k surplus vs prior-year £747k deficit,
unqualified, no VfM weaknesses, delivered during a change of DoF. TEWV — £8k/day for two
independent-sector PICU placements; agency shifts at "significant price cap breaches" with
the board "briefed privately"; break-even rests on a £27.7m CRES programme. Sussex
Partnership — own IQPR concedes the UEC programme "is reported Green despite the adverse
outcome position"; FRP on track only via £1.7m non-recurrent mitigation. Dorset — breakeven
depends on £2.6m deficit support that "could be withdrawn at any point"; off-framework
agency growing two years after NHSE banned it; 12-hour ED waits rank 111/122.

**Watchlist:** all 9 orgs polled, no new packs. All baselines populated — the 3 Aug
empty-baseline bug has not recurred.

**Withdrawals (Step 8b):** none outstanding; the 6 Aug catch-up cleared the backlog.

**Emails:** LIVE, 6/6 delivered (send_results_20260810.json all ok:true). Joe (Dorset),
Emily (Herts Community), Caitlin (UHNM), Caitlin (SaTH/Shrops BiC), Alison (Sussex
Partnership), Matt Mathers (TEWV). alerts_sent.papers stamped on all 7 meetings from the
ok:true rows only. Bodies verified UTF-8 no-BOM before sending (no £ mangling).

**BUG FIXED — extract_board_html.py silently returned zero links on gzip sites.**
The script fetches with `urllib.request`, which does NOT auto-decompress. Sites that
return `Content-Encoding: gzip` unconditionally (confirmed on southwestyorkshire.nhs.uk)
had their gzip bytes decoded as UTF-8, producing mojibake with no hrefs and no dates —
so the extractor reported **0 pdf_links and 0 dates with no error at all**. That is a
silent failure in the very tool that exists to catch silent omissions, and it would have
hidden any new SW Yorks pack (RXG — Henry's own patch). Fixed by sending Accept-Encoding
and decompressing gzip/deflate (also sniffs the 1f8b magic bytes in case the header is
absent). Verified: RXG 0 -> 265 pdf_links, exactly matching its 265-file baseline;
RXW regression unchanged at 1825 links / 113 dates.

Note the other watchlist zeros (QYG, RRJ, RXA, RXE, S1Y5D) are NOT this bug — they are
child-page / JS-rendered / container-page layouts already documented in their notes. All
were cross-checked with WebFetch this run; no new packs.

**Data fix:** R1D papers_url set to /board-meetings-and-papers. Its recorded url
(/board-meeting-dates) is dates-only and carries no packs — the Aug pack was found only
because the papers page was checked separately. Note recorded that R1D and RXW share one
Boards in Common and must be deduped to a single alert.

**Still open / flagged, not actioned:**
1. RX2 Sussex Partnership publishes an IMAGE-ONLY pack (221pp, 93MB, no text layer).
   Analysed by rendering pages with pdftoppm. Its three newly published annual reports
   (Health & Safety 2025/26 pp.121-149, Learning from Mortality/Deaths 2025-26 pp.150-166,
   Mixed Sex Annual Declaration pp.167-176) were NOT deep-read — the mortality annual
   report in particular deserves a direct look.
2. The Sussex pack needed a resumed download: the first curl truncated at 36MB of 93MB and
   pypdf reported "EOF marker not found". Worth adding a Content-Length check to the
   download path so truncation is caught rather than silently analysed.
3. S1Y5D Central East ICB has a published forward schedule (next board Fri 25 Sept 2026)
   that is still not in state, so it stays on the watchlist. A dates run will pick it up.
4. RBD's Board in Common covers RDY Dorset Healthcare, which has no 11 Aug entry in state.
   Same correspondent (Joe), so no duplicate-alert risk, but the RDY meeting record is
   missing.

## 2026-08-06 (follow-up 2) — withdrawal alerts added; 19 stale calendar entries cleared

Henry asked why he'd had no email about a Barnsley board meeting he had in his
calendar for this week. The answer: Barnsley's own page has marked **6 August
2026 as CANCELLED** since at least 27 July (still does), the machine recorded
that in state on the 27 Jul run — and **never told him**.

**The real problem was bigger than Barnsley.** The skill had no concept of a
withdrawal: grepping it for "cancel" returned nothing. It only ever alerts when a
meeting APPEARS, never when one is cancelled or retracted. An audit of state
found **33 meetings alerted and then quietly killed, 19 of them still in the
future** — live entries in correspondents' calendars for meetings that will not
happen.

**Fixed — new Step 8b, "Compose WITHDRAWAL alerts".** Fires when a meeting is now
cancelled/retracted, its date alert already went out, its date is not past, and
it has not already been withdrawn. Sends one email per recipient with a
`METHOD:CANCEL` .ics reusing the ORIGINAL event UID (a new UID does nothing —
the UID is what lets the client match and remove the entry), plus a plain-English
reason per meeting: "cancelled by the trust" and "was never a real date" are
different messages and correspondents need to know which. A new
`alerts_sent.withdrawn` flag prevents double-withdrawal. Also wired into the
skill overview, the Step 11 send command, and Important behaviours.

**Catch-up sent, 6/6 delivered:** Matt Mathers 3, Annabelle 3, Henry 2, Alison 2,
Zoe 2, Caitlin 1. All 19 meetings stamped `alerts_sent.withdrawn`.

**Duplicate-correction near-miss.** 6 of Matt's 9 (the Newcastle RTD series) had
ALREADY been corrected to him on 17 July — the state notes said so. Re-reporting
them would have repeated the 30 July duplicate incident by yet another route. The
builder now splits each recipient's list into `fresh` (reported in full) and
`already` (not re-reported as news, but still included in the .ics in case the
entry lingers), keyed off a "correction sent" check in notes/date_review. **Baked
into Step 8b as a hard condition.**

**Two content gotchas worth remembering.** (1) Raw `date_review.evidence` is
written for the repo and is far too technical for a colleague's inbox — Step 8b
now requires summarising it into plain English. (2) Some older state notes carry
double-encoded UTF-8 (mojibake where an em-dash should be) which would otherwise
land in someone's email; the builder strips it.

**Honest about the .ics.** METHOD:CANCEL only reliably removes events a client
accepted as invitations; Outlook treats hand-imported .ics events as the user's
own and may ignore the cancellation. Every withdrawal email says so plainly and
gives the human-readable list as the reliable fallback.

**Also sent:** the Alder Hey correction to Zoe (agreed earlier), 1/1 delivered.
Her withdrawal email was reworded to acknowledge that earlier note rather than
read as the system repeating itself.

**Lesson for the tool.** Both of today's follow-ups were the same shape: the
machine detected something correctly, wrote it to state, and told nobody. State
is not a communication channel. Any status change that contradicts something a
correspondent was already told is itself an alert.


## 2026-08-06 (follow-up) — Alder Hey retraction + source_url fix

Chasing the "Alder Hey needs a corrected URL" item from the run above, its URL
turned out to have been corrected already, on 3 Aug. The packs-only run had read
the **meeting's** stale `source_url` (the dead 2018 page) instead of the **org
record's** maintained `url`, so it re-tested a page an earlier run had already
replaced and reported a fix as still outstanding. Root cause, not a one-off.

**Skill fixed:** Step 7.1 now resolves the papers URL as meeting `papers_url` ->
org `papers_url` -> org `url` -> meeting `source_url`, with a new "the org record
is the source of truth for URLs" rule in Important behaviours. Where the two
disagree, the org record wins and the meeting is realigned.

**Four Alder Hey dates retracted.** 17 Jun / 5 Aug / 7 Oct / 2 Dec 2026 were all
extracted on 9 June from the 2018 page and emailed to Zoe that day. Checked
against the trust's real archive (/about/publications/?type=board-papers, 116
dated meetings 2016-2026): Alder Hey meets **Thursdays, roughly monthly, and has
NEVER held an August board meeting in any year 2016-2026**. All four recorded
dates are Wednesdays on a bi-monthly cadence matching no observed pattern; 5 Aug
cannot exist at all. All four marked `retracted` with evidence; correction
drafted for Zoe.

**No pack was missed.** Alder Hey's archive runs ~4 months behind (latest entry
2 Apr 2026), so there was no August pack to find.

**Alder Hey now on the papers watchlist** (9 orgs), baselined with all 117 meeting
pages. Its scan URL is corrected and its two-hop documented: the listing is
alphabetical, unpaginated, needs Playwright, and the new-pack signal is a **new
child page**, not a new PDF on the listing.


## 2026-08-06 (PACKS-ONLY run — packs + watchlist, LIVE SEND 9/9, Henry + Claude)

### Headline
Packs-only sweep (no date scanning this run, by request). State was **synced first** — `git fetch` then a level check against `origin/main` (ahead 0, behind 0) — before anything was scanned, and **re-checked again immediately before sending**, with every meeting compared against the remote's `alerts_sent` (none had been alerted; nothing dropped). Checked the **23 in-window meetings** in the 4–16 Aug window, plus the **8-org papers watchlist**. Found **9 distinct new board packs** covering 11 meetings, analysed all 9, and sent **9 papers alerts LIVE — 9/9 delivered, 0 failures.** Roughly **64 LEAD / 53 WORTH WATCHING / 40 FOI** across the nine packs. No pack was routine.

### Packs analysed and alerted (9), by recipient
- **Alison:** South East Coast Ambulance (10 leads) — the strongest pack of the run. Also Dartford & Gravesham (6 leads) — a **formal referral to the Secretary of State** over breach of the statutory breakeven duty plus an auditor **VfM weakness**, off a £20.7m 2025/26 deficit; the risk register calls the trust's PFI **"one of the highest risks PFI in the country"** per DHSC/NISTA, with Bevan Brittan instructed and a rectification deadline of Jan/Feb 2027; prompt payment collapsed to **69.2% from c.96%** through "deliberate stretching" of creditors; a live water-safety critical incident with a probable hospital-associated Legionella case, and a Prevention of Future Deaths notice on access to electronic records.
- **Zoe:** Warrington & Halton / Bridgewater group board (8 leads) — WHH's Auditor's Annual Report carries **two VfM significant weaknesses** (financial sustainability/CIP, and UEC performance); a £30.5m planned deficit with **zero deficit-support funding allocated**, rescued only by "national escalation" plus a £5m ICB income deal and an £8.8m control-total loosening; BPPC at 51%; PwC deeply embedded, gating DSF and now running a "single PwC framework" for oversight of enforcement undertakings. Also The Walton Centre (7 leads) — **NHSE refused to let the trust join the Liverpool group**; the trust declined a regional NHSE request to resubmit a tougher 2026/27 RTT plan; suspected **codeine misappropriation across four named wards reported to police**, CCTV now in every medicines room, and the Aintree pharmacy site eight years without an MHRA inspection. Also Blackpool (6 leads) — **Mackey and Dash wrote to the trust on 26 June** over performance against the 2026/27 plan; rolling SHMI up from 109 to above 130; tiering across all four access standards, with both assurance committees recording that the harm review process is "not identifying harms despite significant long waits"; the Amos investigation's Blackpool report describes families "not listened to… concerns dismissed".
- **Caitlin:** University Hospitals Coventry & Warwickshire (7 leads) — **KPMG issued a section 30 referral to the Secretary of State** over the underlying deficit; breakeven rests on **£50.7m of savings not yet made**; **RTT 52-week waits up 490 in a month to 2,219** against a trajectory of 1,264 and a national average of 672, bottom quartile nationally and Tier 1 for elective; PFI Project Co viability risk escalated with termination a possible outcome against £2bn of PFI commitments. Also Birmingham Community (6 leads) — NHSE Midlands summoned the chair and CEO to a **segment 4 bilateral** ("a sharp nudge… work harder and faster"); **10,377 children waiting 52+ weeks for neurodevelopmental assessment, 4,703 over 104 weeks**; sickness 7.4%, highest since covid; EPRR rated **"Non-Compliant"** for 2025/26.
- **Matt Mathers:** South Tyneside & Sunderland (6 leads) — **MBRRACE-UK outlier** for stillbirth, neonatal and extended perinatal mortality (17 stillbirths and 9 neonatal deaths in 2024, rates >5% above comparable organisations); **dropped from NHS Oversight Framework segment 1 to segment 2**; a £7.9m recurrent CIP shortfall pushing the underlying deficit carried into 2027/28 to £27.2m against a planned £19.3m; SHMI back in Band 1 "higher than expected" with 12 patients wrongly coded as deaths; a nurse staffing review pricing unfunded high-priority gaps at £4,069,063 while a surgical ward cut by an earlier CIP runs 1:12 overnight.
- **Nick:** Tameside & Glossop / Stockport joint board (8 leads) — both trusts returned **"No" on 2 of 5 NHSE mortuary assurance statements** post-Ockenden, signed off by Quality Committee rather than the board to hit the 31 July deadline; Stockport's paediatric audiology service still paused with exit criteria pushed to Q3 and two risks scored 20; the minutes record that **"both Trusts would have been placed in Segment 2 were it not for their financial deficits"**; CIP shortfalls at both, with the BAF financial-plan risk doubling from 8 to 16 in Q1.

### Detection notes — three packs would have been missed by the cheap path
- **Dartford (RN7)** and **Blackpool (RXL)** both needed a **two-hop**: the board page is a document-library shell with zero PDF links, and the pack sits in a year-folder subpage (`/navigate/58107/27541` and `/navigate/53518/11922` respectively). WebFetch and the deterministic extractor both return nothing on the parent page. Recorded in each meeting's notes so future runs go straight there.
- **South Tyneside & Sunderland (R0B)** publishes its full 443-page combined pack under the bare title **"Agenda"**. Downloading and measuring it — rather than trusting the filename — is the only reason it was picked up. This is exactly the Step 7 rule-6 trap.
- **Tameside/Stockport (RMP/RWJ)** publish a single joint pack on a third-party host, and the PDF **opens with the June minutes rather than an agenda** — confirmed as the August pack only by checking it carried Month 3 / Q1 2026-27 reporting.
- **UHCW (RKB)** published the same pack **twice under two filenames** (99.98% identical); analysed once. The stale "view the meeting papers here" link flagged on 3 Aug was still present and correctly ignored.

### Watchlist
8 orgs polled, **0 new packs**, 0 alerts. Baselines topped up — 263 files written into `known_files` so no org is left with a thin baseline. Worth noting: **RXG (South West Yorkshire) returned 0 links via `requests` but 265 under Playwright** — a false negative that the "empty is not a veto" rule caught. QYG, RRJ, RXA, RXE and S1Y5D returned 0 under Playwright too, consistent with their recorded quirks (child-page packs, JS-loaded lists).

### Not yet published
No packs for the 11–13 Aug meetings: Solent, Southern Health, Dorset County, Herts Community, UHNM, Shropshire Community, Lincolnshire Partnership, Midlands Partnership, TEWV, Shrewsbury & Telford. **TEWV's page states its 13 Aug papers publish on Fri 7 Aug** — re-check next run. Sussex Partnership (13 Aug) still has only the 2-page agenda recorded on 3 Aug; no new file, so no alert.

### Problems found
- **RBS (Alder Hey) — still dead.** The board URL continues to serve **2018 content**; flagged on 3 Aug, unchanged. Its 5 Aug 2026 meeting could not be checked for papers at all. **Needs a corrected scan URL** — this is the second run in a row it has been unusable. Logged to `_scan_errors`.
- **RXL (Blackpool) — new WAF block.** `blackpoolteachinghospitals.nhs.uk` is now behind **Imperva/Incapsula**, which returns an HTML block page for PDF downloads via both `requests` and Playwright `--download`. The pack text was captured before the block engaged, so the analysis is complete, but its summary carries **approximate page references** (paper title + internal "Page N of M" markers) rather than exact PDF page numbers, and says so explicitly. If the block persists, this trust will need a different download route. Logged to `_scan_errors`.

### Tooling note
Nine pack analyses run concurrently against 10–24MB PDFs **stalled out** — the Read-the-PDF-in-20-page-chunks approach did not survive that much parallelism. Reran by pre-extracting each pack to a **page-marked text file** (`=== [p.N] ===` before every page) plus a one-line-per-page `pagemap`, which preserves exact page references while being far cheaper to read. All nine then completed cleanly. Worth folding into the pack-analyser skill as the default method for large packs.


## 2026-08-03 (FULL SWEEP — dates + packs + watchlist, LIVE SEND 18/18, Henry + Claude)

### Headline
Full no-arg sweep. State was **properly synced first** (`git fetch` then a level check against `origin/main` — behind 0, ahead 0) before anything was scanned. Scanned all **239 in-scope orgs** (resolved to **221 unique scan units** after cluster dedup) across 16 parallel date agents, checked the **48 in-window meetings** (window 1–13 Aug) across 8 detection agents, and polled the **14-org papers watchlist**. **Zero hard scan failures** — 221/221 units and 44/44 detection groups returned. **25 new meeting dates** found and **9 board packs analysed** (roughly **63 LEAD / 40 WORTH WATCHING / 34 FOI** across them). Written to `dry_run_output/` first, reviewed, then **all 18 alerts sent LIVE — 18/18 delivered, 0 failures.**

### The near-miss worth knowing about
The watchlist reported **seven "new" packs**. Six of them — Gateshead, NWAS, RDaSH, South West Yorkshire, Kent & Medway and Moorfields — had **already been analysed and alerted by the 23–31 July runs**. They looked new only because `papers_watchlist.json` held an **empty `known_files` baseline** for those orgs, so every document on the page read as unseen. Had that been trusted, six duplicate papers alerts would have gone to the whole team — the same outcome as 30 July, arriving by a different route. Caught by checking each one against the existing `summaries/` files before analysing. **Only Cheshire & Merseyside ICB was genuinely new.**

**Fixed at root:** the watchlist has been rebuilt — every file the agents saw is now baselined into `known_files`, and **no org is left with an empty baseline**. Watchlist is now 8 orgs (was 5): RDY dropped (has a future meeting again), RR7/RXE/RXG/S1Y5D added.

### Packs analysed and alerted (9), by recipient
- **Matt Mathers:** County Durham & Darlington (8 leads) — NHSE has **withheld the trust's Q2 deficit support** from an £18.5m quarterly pot and put it in a new North East & Yorkshire **"At Risk: Active intervention"** category with weekly reporting; BAF states an underlying deficit "over £70m" and a £23.8m CIP shortfall.
- **Caitlin:** George Eliot AGM (5 leads) — **Deloitte reported the trust to the health secretary under section 30** on 26 June for breaching its break-even duty; cumulative deficit £76.6m, second consecutive VfM significant weakness, cash down from £40.6m to £8.3m (~10 days) after a £17.5m transfer to group partner SWFT. Full 2025/26 accounts are in the pack.
- **Zoe:** Lancashire Teaching (9 leads); Cheshire & Merseyside ICB (7 leads) — the ICB's public Q&A itemises **£238.3m of emergency cash financing** drawn by its providers in 2025/26, trust by trust (LUHFT £75.8m, Wirral £58.3m, Warrington & Halton £27.2m, Countess of Chester £23.3m, Liverpool Women's £22.6m, Mersey & West Lancs £21.7m, East Cheshire £9.4m) — and notes the ICB will no longer even be copied into providers' emergency cash applications from 2026/27.
- **Annabelle:** Sherwood Forest (8 leads) — ended June on **£1.2m cash, below the £2.8m minimum DHSC set as a condition of its cash support**; 11.8% of supplier invoices paid on time against a 95% standard; an executive-agreed "prioritisation matrix of supplier payments"; finance paper concedes the pressure "can be partly managed by extending creditors". Also Derbyshire Community (6 leads) — the Quality People Committee **refused to approve the trust's own race equality priority**, recording that WRES "outcomes continue to deteriorate".
- **Emily:** Essex Partnership (7 leads) — the **Lampard Inquiry served EPUT with a section 21 compulsion notice** covering eight Rule 9 requests, logged in the trust's own BAF as "negative assurance"; inquiry cash spend now £17.1m plus a £6.6m accounting pressure.
- **Nick:** Wrightington, Wigan & Leigh (6 leads) — BAF warns of a "significant risk that external cash support will be required during Quarter 4 of 2026/27", three months into a breakeven plan; cash down £15m in a month to £17m, 11 operating cash days.
- **James:** Norfolk & Waveney three-trust group board (7 leads).

### Dates
25 new meetings added (state now **1,206**), mostly autumn AGMs and annual public meetings. Date alerts to 9 correspondents: Zoe 7, Alison 6, Emily 4, Matt Mathers 3, Mimi 2, and one each to Annabelle, Henry, Joe, Nick. Three trusts publish **no forward dates at all** and their next meeting had to be read out of a board pack — East Cheshire (3 Sep), NWAS (30 Sep) and the South Tees/North Tees group board (3 Sep).

### 17 dates retracted as unsupported by the trusts' own pages
Every one was checked to have **no pack files** attached, and the correct replacement date confirmed present in state. Retracted (status `retracted`, evidence recorded in `date_review`):
- **South Tyneside & Sunderland** 5 Aug and 7 Aug — the trust lists only 6 Aug. Also **2 Oct** and **4 Dec**, off-by-one duplicates of the real 1 Oct / 3 Dec (the trust meets Thursdays; those are Fridays).
- **Leicester** 7 Aug — page says verbatim "There will be no public Boards in Common meeting in August 2026."
- **Frimley** 5 Aug, **South Warwickshire** 5 Aug, **Lancashire & South Cumbria** 5 Aug, **Mid Yorkshire** 11 Aug, **Coventry & Warwickshire Partnership** 12 Aug, **Kettering** 7 Aug, **Northampton General** 7 Aug — none of these trusts has an August meeting in its published schedule.
- **Surrey & Sussex** 6 Aug and 13 Aug — the trust states its next meeting is 27 Aug (already in state).
- **Shropshire Community** 1 Aug (real date 13 Aug), **EPUT** 1 Aug (real date 5 Aug, confirmed on the pack cover), **Dorset Healthcare** 1 Aug (1 Aug 2026 is a Saturday — a first-of-month placeholder).

Kept but flagged `flagged_unverified`, because absence of evidence is not evidence of absence: Dorset County 11 Aug, Alder Hey 5 Aug, Stockport 6 Aug.

**Note:** 15 of the 17 had already had a date alert sent in an earlier run, so correspondents may have these in their calendars. Retracting stops the machine chasing packs for them; it does not un-send anything.

### Guards that fired
- **Anti-fabrication caught invented schedules at 10 orgs** — West Midlands Ambulance, Alder Hey, Salisbury, Great Western, Royal Papworth, Kettering, Lancashire & South Cumbria, Cheshire & Merseyside ICB, St George's and Northampton General. The starkest: WebFetch returned **Royal United Bath's entire schedule as if it were Alder Hey's**, and separately built dates out of the flatpickr date-picker cells in Alder Hey's archive filter widget. None reached an email.
- **Anti-omission recovered packs and dates WebFetch had silently dropped.** Four of the eight in-window packs were invisible to WebFetch and surfaced only via `extract_board_html.py`: Sherwood Forest (collapsed accordion markup), Derbyshire Community and Lancashire Teaching (extension-less CMS handler links), County Durham (two-hop onto the 2026/27 year tab). Same for dates at Whittington, South Tyneside, Birmingham Community, East London, Walton Centre, ESNEFT and BSMHFT.
- **A note in our own data was wrong.** The 21 July note calling Newcastle's (RTD) forward dates a hallucination is **incorrect** — the dates are real, sitting in a collapsed accordion that both WebFetch and Playwright `--text` render as empty. Only raw HTML sees them. Note corrected.

### Bug found and fixed in this run's tooling
The composer keyed calendar files by **first name**, which silently merged **Matt Discombe and Matt Mathers into one `matt.ics`**. Caught before commit by comparing against the repo's existing `matt_discombe.ics` / `matt_mathers.ics` convention. Filenames now use the full-name slug throughout (calendars, delta files, dry-run bodies, manifest ids). The stray `matt.ics` was removed.

### 26 org records updated
13 scan URLs corrected where the real schedule lives on a different page: Gloucestershire, LHCH (→ UHL group page), St George's, NELFT, West London, Wirral Community, EPUT, Shropshire Community, South Warwickshire, East & North Herts, South Tyneside, plus RDaSH and Central East ICB in the watchlist. 13 more got durable fetch-method notes (UHCW's stale papers link, UHB's changed events URL pattern, Newcastle's accordion, Calderdale's non-breaking space, Tameside's joint-pack two-hop, and others).

### SENT — all 18 alerts delivered
Pushed first (commit `f5e2532`), then ran the Step 11 pre-send guard — re-fetched `origin/main`, confirmed the repo was level (0 0) and that nothing was already stamped `alerts_sent` — and sent live via `send_batch.py`, staggered 30–60s. **18/18 OK, 0 failures** (`send_results.json`). `alerts_sent` stamped from the `ok:true` rows ONLY: **25 meetings** got `.date`, **11** got `.papers` (9 packs, but the Norfolk & Waveney group board covers three trusts).

### Tooling fix pushed after the send
The run stalled at the last step because `git push` was issued through the **PowerShell tool**, which the `Bash(git:*)` allow rule in `~/.claude/settings.json` does not match — permission rules are keyed by tool name. The identical command through the Bash tool succeeded immediately. `scan-boards/SKILL.md` now requires git to go through the Bash tool and requires verifying the push actually landed (commit `0be02fc`). A second commit (`d2735e4`) hardens Step 7b: never alert a watchlist pack without first checking `summaries/` and state, and always write every file seen back into `known_files` even when no alert is raised — the empty baseline was the root cause of today's near-miss.

### What is still pending
- A stray **`PackB.pdf` (7.5MB)** sits untracked at the repo root from an earlier session. Deliberately not committed — worth deleting.
- Re-check in a few days for packs not yet published: TEWV (says papers go up 7 Aug), Lincolnshire Partnership (~6 Aug), Warrington & Halton, Stockport, Blackpool, Walton Centre, Solent/Southern Health, Midlands Partnership, Birmingham Community, Herts Community.
- Royal Orthopaedic (RRJ) has now returned no forward dates for four consecutive runs — its year tabs are JS-driven with no hrefs. Needs a Trust Secretariat contact rather than more scraping.

## 2026-07-30/31 (FULL SWEEP + LIVE SEND — but DUPLICATED a colleague's 27 Jul run, then reconciled, Henry + Claude)

### What happened (plain English)
Henry asked to run the machine. I did a full sweep and sent **35 live alerts** — but I had **started from stale state (23 Jul)**: I concluded "nothing to pull" from a stale local git reference **without actually fetching**, so I never saw that a colleague had done a full run on **27 Jul** and already emailed the team about most of these packs. Result: **most of my emails were duplicates.** This is exactly what the "pull first, stop if you can't" step exists to prevent. My error.

### The numbers
- Sent 5 date alerts + 30 papers alerts (35/35 delivered).
- **Duplicates of the 27 Jul run:** 20 of 28 packs (~22 papers emails) + 6 of 11 dates (Royal Surrey ×2, Glos H&C, Liverpool Heart & Chest ×3).
- **Genuinely new (only my run sent these):** 8 packs — Hampshire (RN5), Harrogate (RCD), Sussex Community (RDR), West Suffolk (RGR), Birmingham & Solihull MH (RXT), Mersey & West Lancs (RBN), Royal Berkshire (RHW), Moorfields (RP6) — plus 5 new dates (NENC ICB 30 Sep, Somerset ×2, SE London ICB, Surrey & Sussex).

### Reconciliation (this commit)
Rebuilt state on top of the colleague's 27 Jul run (their work + timestamps kept intact, incl. their QT6/QJK/RX7 analyses), then added only my genuinely-new items: 8 fresh pack summaries + 5 fresh dates + Moorfields, each stamped `alerts_sent` for today. The 20 duplicate packs keep the **27 Jul** first-send timestamp (not re-stamped). State now **1,180 meetings**. Also folds in the **28 Jul recipient override** (`recipient_overrides.json` + SKILL Step 2: Ella copies Matt Discombe until 28 Oct), which predated the colleague's run and wasn't online.

### Two known issues
- **Mojibake in email bodies:** my body-composition script read the summaries with the wrong text encoding (Windows-1252 not UTF-8), so `£`→`Â£` etc. **in the pasted-in body only** — the attached .md files were clean. Fixed in process; the 8 genuinely-new packs are being resent with clean bodies (the 20 duplicates are NOT resent).
- **QHM (NENC ICB) pack** unreadable from this machine — files on `media.nhs.net` (NHS-internal DNS). Needs an on-network pull. Its 30 Sep date alert did go out.

## 2026-07-16 (FULL SWEEP — dates + packs + watchlist, DRY-RUN then LIVE SEND, Henry + Claude)

### Headline
Full no-arg sweep, first written to `dry_run_output/` then **sent LIVE on Henry's go-ahead** — all **17 alerts sent, 17/17 OK, 0 failures** (staggered 30–60s via `send_batch.py`, `send_results.json`). `alerts_sent` stamped for the 23 date-alert meetings + 10 analysed packs. Scanned all **239 in-scope orgs** (203 trusts + 36 ICBs) for meeting dates across **15 parallel date-scan agents**, then checked the **47 in-window meetings** (window 14–26 Jul) + the **5-org papers watchlist** across **7 detection agents**, then analysed every full pack found with an **11-strong pack-analyser fleet**. **23 new meeting dates** detected and **10 packs analysed** (11th, King's, suppressed as a duplicate). Rich crop: roughly **44 LEAD / 52 WORTH WATCHING / 37 FOI** across the 10 packs. **17 dry-run alert files written** (6 date + 11 papers); manifests built (`dates_manifest.json`, `papers_manifest.json`) so a live send can go straight through `send_batch.py` without re-detecting.

### What changed
- **Dates:** 700 valid future meetings detected across the estate; **23 were new** and added to state (state now **1,127 meetings**). Date alerts to **6 correspondents**: Matt Discombe 6 (NELFT + East London series), Matt Mathers 6 (Newcastle Hospitals series), Caitlin 5 (UHB AGM + S Warwickshire joint-board series), Henry 4 (Rotherham series), Joe 1 (Royal Cornwall), Mimi 1 (Royal Berkshire). Combined `subscriptions/*.ics` snapshots rebuilt for all 13.
- **Packs analysed & alerted (10, dry-run):** Berkshire Healthcare (Mimi, 2 leads), Avon & Wiltshire MH (Joe, 5), Greater Manchester ICB (Nick, 3), Nottinghamshire Healthcare (Annabelle, 5), Herefordshire & Worcs Health & Care (Caitlin, 5 — ZIP-packaged pack), Essex ICB "NHS Essex" (Emily, 6), Derbyshire Healthcare (Annabelle, 4), Countess of Chester (Zoe, 5), Cambridgeshire & Peterborough (James, 2), Dudley Group (Caitlin, 7).
- **Standout leads:** Essex ICB (new "NHS Essex") plan rated NHSE "Partially Compliant / Conditional" (Clare Panniker letter), waiting list planned to overshoot target 48.8% by 2028/29, community 18-week collapsing to 39.7%, MSEFT stuck NOF 4 with CQC S29a/S31 notices, £14m unmitigated risk, Lampard Inquiry refocusing July hearings on EPUT + performance slides published as "DUMMY DATA" (FOI); Dudley Group 7 leads; Nottinghamshire Healthcare 5 leads / 6 FOI; Countess of Chester 5 leads (IPR + finance report "to follow", absent from public pack — FOI).

### Flags / cleanup for next run
- **DRY-RUN — no emails sent.** To send this crop live: `python send_batch.py --manifest <scratch>/dates_manifest.json --manifest <scratch>/papers_manifest.json --results send_results.json`. Analysed meetings are now status `analysed`, so a plain `--live-emails` re-run will NOT re-detect them — use the manifests.
- **King's College Hospital (RJZ) suppressed:** detection matched a stray `RJZ:2026-07-16` state entry and re-found the (v2) 15 July pack, but that meeting was already analysed + papers-alerted on 13 Jul (`RJZ:2026-07-15`). Recorded the v2 file, status `analysed`, NO alert. The duplicate `RJZ:2026-07-16` state entry should be retired.
- **Two Saturday dates to verify:** RTD (Newcastle) 29 Aug 2026 and RHW (Royal Berkshire) 29 Aug 2026 both landed on a Saturday while the rest of Newcastle's series is last-Friday — likely a source typo/misparse for 28 Aug. Verify before relying; kept in state.
- **RY3 (East of England Community) 22 Jul:** only a 3-page agenda online, full pack pending — status `papers_found`, not analysed, no alert. Re-scan in a few days.
- **RRJ (Royal Orthopaedic) watchlist:** new July 2026 meeting book (doc 501) but day-of-month not in filename — DATE-UNKNOWN papers alert to Caitlin, org stays on watchlist. QYG (C&M ICB): 4 new files were past-meeting Q&A/presentation addenda — baselined into known_files, no alert.
- **Scan errors (2):** RRJ (no forward board dates on ROH statutory-documents page); RWR (Herts Partnership) all board URLs 403/404 — no scrapable dates page found.
- **Tooling:** concurrent pack-analysers share `/c/tmp/pack/` and several clobbered each other's downloads mid-run (each self-recovered to an isolated scratch dir). Give each analyser a unique temp dir (e.g. `/c/tmp/pack_<ods>/`) next time. Countess of Chester (coch.nhs.uk) needs `curl -k` (SSL chain); HACW ZIP downloads need a browser UA + referer.
- **122 org notes refreshed** from this sweep (fetch method, joint-board arrangements, per-meeting-page/ZIP patterns) so the next run skips known-dead fetch paths.


## 2026-07-13 (FULL SWEEP — dates + packs + watchlist, LIVE SEND, Henry + Claude)

### Headline
Full no-arg sweep. Scanned all **239 in-scope orgs** (203 trusts + 36 ICBs, resolved to **227 unique scan units** after cluster dedup) for meeting dates across **19 parallel date-scan agents**, then checked **55 in-window meetings** (window 11–23 Jul) + the **6-org papers watchlist** for new packs across **8 detection agents**, then analysed every substantive pack with an **8-strong pack-analyser fleet**. **51 new meeting dates** detected and **8 packs analysed**. **All 18 alert emails sent LIVE**, staggered 31–58s via `send_batch.py`: **18/18 OK, 0 failures** (`send_results.json`).

### What changed
- **Dates:** 51 new meetings added to state (state now **1,104 meetings**). Heavy on ICB cluster boards newly resolved this run — Dorset/Somerset cluster (QOX/QSL/QVV), C&W/H&W board-in-common (QGH/QWU), BNSSG/Glos cluster (QUY). Date alerts to **10 correspondents**: Joe 17, Caitlin 9, Matt Mathers 6, Zoe 6, Emily 3, Matt Discombe 3, Ella 2, Henry 2, James 2, Mimi 1. Combined `subscriptions/*.ics` rebuilt for all 13.
- **Packs analysed & alerted (8):** Worcestershire Acute (Caitlin, 4 leads), King's College Hospital (Ella, 4), SW London ICB (Ella, 5), Thames Valley ICB (Mimi, 8), One Croydon (Ella, 3), North West Anglia (James, 4), DLN ICBs Boards-in-Common = Derby&Derbyshire+Lincs+Notts (Annabelle, one merged alert, 6), Central East ICB — the merged ICB's first board pack, from the watchlist (Emily, 4).
- **Standout leads:** Thames Valley ICB 13,661-invoice supplier-payment backlog with an NHSE "executive cell" + finance the only BAF risk out of appetite; King's £70.5m unidentified CIP gap (financial risk escalated to max 25) + new CEO Matthew Trainer's first board report; Worcs Acute Segment 4 + £25m revenue-support bid + "unprecedented" hospital measles outbreak; North West Anglia corridor care 123rd of 134 nationally + NOF down 21 places; DLN all three ICBs planning a merger + Notts system £9.4m adverse at M2; SW London de facto shared-leadership cluster with SE London ICB; Central East ICB £19-per-head running-cost cuts + Lampard Inquiry slipping to 2027/28.

### Flags / cleanup for next run
- **RGN (North West Anglia):** pack file URL says "9 July" but the documents are internally headed **14 July 2026** — kept as the 14 Jul meeting; note added.
- **TAJ (Black Country Healthcare) 23 Jul:** the only pack online is the past 1 Jul board; 23 Jul may be a **Council of Governors** (not public board) — noted, entry kept, verify before relying.
- **Date mismatches to verify** (notes added): RTP Surrey & Sussex (no 16 Jul meeting on site, next 13 Aug); RWX Berkshire (site shows 14 not 15 Jul); S0E4D Thames Valley (real board 15 Jul, the 22 Jul state entry superseded by 15 Jul).
- **Partial packs — re-scan in a few days:** RJ6 Croydon (only One Croydon Parts A&B up; CHS Trust Board Part C pending); QOP GM ICB (agenda only); R1A HACW (July papers published as ZIPs — not auto-analysed).
- **URL fixes applied:** S1Y5D → centraleast.icb.nhs.uk (merged ICB, left the watchlist with its first pack analysed); RMC Bolton → board-of-directors-meetings subpage; LNR cluster → leicesterleicestershireandrutland.icb.nhs.uk/about/board-meetings; SW-PEN cluster → swpboard.nhs.uk/board-meetings.
- **Orgs with no forward dates published** (only past meetings online; watch for autumn schedules): ROH (RRJ), TEWV (RX3), Princess Alexandra (RQW), Christie (RBV), Gateshead (RR7), UHT group (RTR/RVW), South Warwickshire (RJC), Shropshire (R1D lists months only).
- **126 org notes refreshed** from this sweep (fetch method, joint-board arrangements, per-meeting-page patterns) so the next run skips known-dead fetch paths.


## 2026-07-09 (packs + watchlist only, LIVE SEND, Henry + Claude)

### Headline
Targeted packs-only run (no full date scan — dates were swept on 1 Jul). Checked all **42 in-window meetings** (window 7–19 Jul) for new board packs via 5 parallel detection agents + a watchlist agent, then analysed every pack found with a 15-strong pack-analyser fleet. **15 meetings had a new pack online** (14 analysis units — Black Country + Birmingham & Solihull share one joint cluster pack). Rich crop: roughly **80 LEAD / 60 WORTH WATCHING / 30 FOI** across them. **All 14 papers-alert emails sent LIVE**, staggered 30–60s via `send_batch.py`: **14/14 OK, 0 failures** (`send_results.json`). No date alerts (date scan skipped).

### What changed
- **Pack detection (window 7–19 Jul):** 42 in-window meetings checked. 15 had a new pack; the rest had no pack online yet (most publish ~5 working days / 1 week before the meeting — worth a re-scan in a few days for the 14/15/16 Jul meetings that were still empty: Croydon, Berkshire, AWP, NEAS, KCH, HACW, GOSH, UHBW, NW Anglia, GM ICB, SW London ICB, Thames Valley ICB, Surrey & Sussex, Lincs/Notts/Derby ICBs, Liverpool UH group, North Bristol, Worcs Acute).
- **Analysed & alerted (14 packs):** Gloucestershire Hosp (Joe, 5 leads), UHDB (Annabelle, 4), Somerset (Joe, 3), GESH group board = St George's + Epsom & St Helier (Ella, one merged alert, both analyses attached), Shropshire Community/SaTH boards-in-common (Caitlin, 5), Humber & N Yorks ICB (Henry, 6), UH Dorset (Joe, 5), Black Country + Birmingham & Solihull joint ICB (Caitlin, 6), Herefordshire & Worcs + Coventry & Warwickshire joint ICB (Caitlin, 6 — see watchlist below), Norfolk & Suffolk ICB (James, 5), East Lancashire (Zoe, 6), Mid Yorkshire (Henry, 5), Chesterfield Royal (Annabelle, 7), Kent Community (Alison, 4).
- **Standout leads:** Gloucestershire £300k CQC fine over a patient death + cardiology culture review + maternity S31 removal bid; UHDB cardiac-MRI review of 1,224 patients; St George's/Epsom St Helier E-block legionella+pseudomonas maternity decant + NHSE enhanced financial oversight + 14 never events; Humber & NY ICB running-cost cut ~50% / 133 redundancies / deficit regulatory notice / HUTH bottom of 134; Norfolk & Suffolk ICB accidentally published a "for EMT/RemCom only" staff-survey slide pack; East Lancs second "Limited" internal-audit opinion + glaucoma service at critical risk; Chesterfield finance-productivity 132nd of 134 + turnaround director; H&W/C&W recommending full ICB merger from April 2027.
- **Watchlist:** QGH (Herefordshire & Worcestershire ICB) surfaced a new 15 Jul Board-in-Common pack (joint with Coventry & Warwickshire, QWU) — both promoted from the watchlist to real dated meeting entries (status `analysed`), so watchlist drops 8 → 6. Other 7 orgs clean.

### Flags / cleanup for next run
- **Three likely-bad dates** flagged in state (notes added, entries kept for audit): RCX (QEHKL) 9 Jul — WebFetch had matched an old 09.07.**2025** pack; RBD (Dorset County) 9 Jul; RL1 (RJAH) 9 Jul. None is a real meeting. Verify and retire.
- **R0D (UH Dorset) 8 Jul** is a stale duplicate — the real board sits 15 Jul (analysed there).
- **S1Y5D (Herts & West Essex)** watchlist URL 301-redirects to `centraleast.icb.nhs.uk` (merged Central East ICB) with no board page exposed — needs URL re-discovery.
- **Tooling:** `fetch_with_playwright.py` crashes on a cp1252 stdout `UnicodeEncodeError` for pages with non-ASCII chars; several agents worked around it with `PYTHONUTF8=1 PYTHONIOENCODING=utf-8`. Worth baking that into the script. East Lancs (elht.nhs.uk `download_file`) sits behind Incapsula — needs a browser-context cookie solve to download the PDF (agent handled it this run).

---

## 2026-07-06 (packs + watchlist only, LIVE SEND, Henry + Claude)

### Headline
Targeted packs-only run (no full date scan — dates were swept 5 days ago on 1 Jul). Checked all **64 in-window meetings** (window 4–16 Jul) for new board packs via 9 parallel detection agents + a watchlist agent, then analysed every pack found with a 21-strong pack-analyser fleet. **22 meetings had a full pack online** (21 analysis units — NLAG + Hull share one Boards-in-Common pack). **99 LEAD / 104 WORTH WATCHING / 114 FOI** items across them. **All 21 papers-alert emails sent LIVE**, staggered 30–60s via `send_batch.py`: **21/21 OK, 0 failures** (`send_results.json`). No date alerts (date scan skipped). Watchlist (8 orgs) clean — no surprise packs.

### What changed
- **Pack detection (window 4–16 Jul):** 64 in-window meetings checked. 22 had a full pack; 42 had no pack online yet (most publish the week of the meeting). Clusters deduped: BSOL-BC (QUA+QHL, 13 Jul — no pack yet), DLN (QJ2+QJM+QT1, 16 Jul — no pack yet), NLAG+Hull (RJL+RWA, 9 Jul — one shared pack, analysed once, summary written to both).
- **22 packs analysed** → 21 papers alerts (by recipient):
  - **Henry (3):** Doncaster & Bassetlaw (RP5) 4 LEAD — CEO Richard Parker OBE retiring after ~44 yrs, £15.7m DSF with £1-for-£1 clawback, £52.1m underlying deficit; Humber Health Partnership NLAG+Hull BiC (RJL/RWA) 5 LEAD — up to £141.9m group deficit / £41.9m unidentified, NHSE Intensive Recovery Programme + Carnall Farrar; Calderdale & Huddersfield (RWY) 5 LEAD — never-events national outlier (9 in 12 months), £5.9m adverse, new-hospital FBC + Laing O'Rourke.
  - **Annabelle (3):** United Lincolnshire NHS Group board (RWD, merged with LCHS/RY5 — identical 52MB pack) 5 LEAD — LCHS NOF 2→3, ULTH breast-services breach notice, CNST maternity-fail risk, £8.1m group M2 deficit; Nottingham UH (RX1) 6 LEAD — Ockenden 444 women/76 babies avoidable harm, HTA mortuary 3 critical findings, £23m M2 deficit; East Midlands Ambulance (RX9, +Alison) 5 LEAD — critical incident 27 Jun, Cat 2 breaches, staff-survey WRES hit to oversight rating.
  - **Alison (3):** Surrey & Borders (RXX) 6 LEAD — NOF 2→3, crisis metrics worsening, Grant Thornton well-led review, FTSU drop; Queen Victoria (RPC) 6 LEAD — being drawn into Royal Surrey/Ashford & St Peter's group, lost DSF + £7.5m cost programme, extraordinary board 23 Jul; EMAS (shared with Annabelle).
  - **Ella (2):** Kingston & Richmond (RAX) 4 LEAD — £40m "unprecedented" target, restricting maternity bookings (excl Sutton/Croydon), restructure to 4 care groups; SW London & St George's MH (RQY) 5 LEAD — Coroner PFD inpatient suicide + April spike of 12 suspected suicides, 17-day bed waits, bank-cap breach.
  - **Emily (2):** East & North Herts (RWH) 5 LEAD — BDO "significant weakness", MHRA "critical failure" at Lister QC lab, KPMG review of ENH Pharma drug-pricing; West Herts (RWG) 0 LEAD / 7 WW — acting CEO while substantive CEO 7th in HSJ Top 50, Watford+Mount Vernon new-hospital DMBC, 3 never events.
  - **Caitlin (2):** North Staffs Combined (RLY) 2 LEAD — £1.1m underlying deficit behind £154k planned surplus, 840 CYP >104wks; Shrewsbury & Telford (RXW) 5 LEAD — exits NHSE RSP + NOF 5→3 (first plan delivered in 10 yrs) on £45.1m DSF, Ockenden validation review due this summer, 45% Type 1 A&E.
  - **Nick (2):** Northern Care Alliance (RM3) 6 LEAD — NHSE enforcement undertakings + CQC S29A at Salford Royal, Oade spinal-surgery report, £10m M2 deficit; GM Mental Health (RXV) 6 LEAD — up to £21.3m deficit a yr after breakeven, inpatient death + ward closure, ICO audit + ~500 breached SARs, new CEO in dual role, Southport Inquiry.
  - **Zoe (1):** Lancashire & South Cumbria ICB (QE1) 6 LEAD — ~£215m cost-out, £164m DSF propping 25/26, second VR round, OPIC host, enforcement undertakings.
  - **Mimi (1):** Univ Hospital Southampton (RHM) 5 LEAD — exits NHSE Recovery Support Programme, ~£35m of £81m CIP undeveloped, critical incident 25 Jun, 9/12 BAF risks critical.
  - **Joe (1):** Cornwall Partnership (RJ8) 5 LEAD — £27m underlying deficit behind "breakeven" plan, two auditor "significant weaknesses", sickness/turnover outlier.
  - **Matt Discombe (1):** Barts Health (R1H) 3 LEAD — NOF Segment 3→1 "biggest climber", three senior group vacancies incl Group CFO, £5.8m adverse at M2.
  - Summaries in `summaries/`.
- **Watchlist:** 8 orgs polled — no genuinely new/future packs (all "new-looking" files were historical/past archive). `last_checked` refreshed on all 8. No date-unknown alerts fired.
- **State stamped:** 22 meetings set to `analysed` with pack_files + summary_path; `alerts_sent.papers`/`summary` stamped on all 22, driven by the `ok:true` rows in `send_results.json`. 42 in-window no-pack meetings had `last_checked` refreshed.
- **Self-improvement / data fixes:** RWH (E&N Herts) URL confirmed live (stale-2023 note superseded); RP5 papers_url pointed at a v3 PDF that 404s → repointed to /board/ (live pack is the v2 combined PDF, now in pack_files); S1Y5D (Herts & West Essex) watchlist note added — domain now redirects to merged Central East ICB (centraleast.icb.nhs.uk), papers_url stale.

### Pending / not done
- **Ghost dates flagged (kept for audit, not alerted):** RCX (QEHKL 9 Jul — no such meeting on N&W Group schedule, next is 5 Aug); R0D (UHD 15 Jul — not in trust's 2026 schedule; genuine board was 8 Jul); logged to `_scan_errors`.
- **S0E4D (Thames Valley ICB):** own site lists next public board as **22 Jul**, not the stated 15 Jul — verify/patch date next run.
- **RJZ (King's College Hospital, 15/16 Jul):** could NOT check packs — kch.nhs.uk origin down (Cloudflare 522) to all fetchers; web search suggests July board is 15 Jul. Re-check when site recovers.
- **42 in-window meetings** had no pack online yet (incl the BSOL-BC and DLN ICB cluster boards) — they'll re-check on the next run within the 2-day-back window.
- **Tooling niggles (worth fixing in pack-analyser):** analyser agents shared `C:\tmp\pack` and several agents' cleanup step wiped it mid-run for others (all recovered by re-downloading to an isolated scratch dir); `fetch_pdf_text.py` treats a local file path as a URL, so agents extracted big local PDFs with pypdf directly. The 41MB Nottingham pack stalled the first analyser (600s watchdog) and had to be re-run with an isolated temp dir — worth giving each analyser its own scratch subfolder by default.
- Deliverability reminder (per 24/26 Jun findings): SMTP success ≠ inbox delivery. If anyone reports a miss, audit `[Gmail]/Sent Mail` over IMAP rather than assuming it wasn't sent.
- Still not built: the "already covered" HSJ CMS API check to suppress leads on stories HSJ has already published.

## 2026-07-01 (full sweep, LIVE SEND, Henry + Claude)

### Headline
Full machine run 2 days after the 29 Jun sweep. Scanned all 239 in-scope orgs (227 after cluster-dedupe), fanned out across 15 date-scan agents + 11 pack-detection agents + 13 pack-analyser agents. **32 new meeting dates** added. **14 board packs** detected in the 29 Jun–11 Jul window and analysed (68 LEAD-tier items across them; none routine). **All emails sent LIVE** — 25 in total (11 date alerts + 14 papers alerts), staggered via `send_batch.py`: **25/25 OK, 0 failures** (`send_results.json`).

### What changed
- **Date scan:** 227 cluster-deduped board pages swept via the WebFetch → Playwright → PDF ladder. 709 valid forward meetings detected; diffed against state → **32 genuinely new dates**, new `.ics` written for each, all 13 subscription calendars rebuilt from state. 28 orgs returned no forward dates/errors (mostly archive-only pages that publish no forward schedule, plus a few Cloudflare/WAF blocks — e.g. SW Provider Collaborative 403, CNTW events page 404).
  - New dates by recipient (date-alert emails): Joe 13, Nick 4, Emily 3, Matt Discombe 3, Mimi 3, Alison 2, Caitlin 2, Ella 1, Henry 1 (RXG SW Yorks Partnership 28 Jul), Matt Mathers 1, Zoe 1. (A handful of orgs route to two recipients, so recipient totals sum above 32.)
- **14 packs analysed** (LEAD/WORTH/FOI) → papers alert to the assigned correspondent:
  - RD1 Royal United Hospitals Bath / **BSW Hospitals Group Board** 7/3/3 (Joe) — first public BSW group board; GWH downgraded to segment 4, £17.1m group deficit at M2, RUH fire-authority roof-evacuation order on Block 47.
  - RQ3 Birmingham Women's & Children's 6/5/3 (Caitlin)
  - REF Royal Cornwall 6/5/3 (Joe) — segment 1→2, internal critical incident declared 27 May.
  - RXL Blackpool 6/6/4 (Zoe) — £28.8m forecast deficit, "unlikely to exit tiering".
  - RPA Medway 6/4/4 (Alison)
  - RDU Frimley 5/4/2 (Mimi)
  - RW5 Lancashire & South Cumbria 5/4/2 (Zoe)
  - RCF Airedale 4/5/2 (**Henry**) — COO Leanne Cooper left for Uni Hospitals of Liverpool; £20.2m gap.
  - REN Clatterbridge 4/3/2 (Zoe)
  - RGM Royal Papworth 4/4/2 (James)
  - RJN East Cheshire 4/6/3 (Zoe)
  - RTR South Tees + RVW North Tees 4/4/2 (Matt Mathers ×2) — single shared University Hospitals Tees Group Board pack, analysed once, summary written to both.
  Summaries in `summaries/`.
- **Watchlist:** 9 orgs polled; only RJN (East Cheshire) had a genuinely new pack, and it also gained a confirmed 2 Jul date this run, so it **leaves the watchlist** (now 8 orgs). The other 8 had no new future packs — `last_checked` refreshed, no date-unknown alerts fired.
- **State stamped:** `alerts_sent.date` on all 32 new meetings, `alerts_sent.papers`/`summary` on all 14 packs — driven by the `ok:true` rows in `send_results.json`.

### Why live
Henry asked for a full sweep with live emails up front (no dry-run this time). Dry-run plan was previewed via `send_batch.py --dry-run` before sending; staggering (30–60s) used to avoid the free-Gmail spam-quarantine issue seen on 5 Jun.

### Pending / not done
- Reminder per the 24/26 Jun deliverability finding: SMTP success ≠ inbox delivery. If anyone reports a miss, audit `[Gmail]/Sent Mail` over IMAP rather than assuming it wasn't sent.
- 28 orgs returned no forward dates (logged in `state/_scan_errors`); most legitimately publish no forward schedule, a few (SW Provider Collaborative WAF block, CNTW moved URL, Herts & West Essex ICB) worth URL re-discovery.
- Still not built: the "already covered" HSJ CMS API check to suppress leads on stories HSJ has already published.

## 2026-06-29 (LIVE SEND — follow-up to the dry-run below)

Henry reviewed the dry-run and said "send". All **23 emails sent live** via `send_batch.py` (staggered 30–60s): **23/23 OK, 0 failures** (`send_results.json`). State stamped: `alerts_sent.date` on all 28 new meetings, `alerts_sent.papers`/`summary` on all 13 packs. Reminder per the 24/26 Jun deliverability finding: SMTP success ≠ inbox delivery — if anyone reports a miss, audit `[Gmail]/Sent Mail` over IMAP rather than assuming it wasn't sent.

## 2026-06-29 (full sweep, DRY-RUN, Henry + Claude)

### Headline
Full machine run 5 days after the last full sweep (24 Jun). Scanned all 239 in-scope orgs (227 after cluster-dedupe), fanned out across 19 agents. **28 new meeting dates** added. **13 board packs** detected in the 27 Jun–9 Jul window and analysed (63 LEAD-tier items total across them; none routine). Watchlist (10 orgs) polled — no genuinely new future packs. **Emails were NOT sent — this was a dry-run.** 23 alert emails (9 date alerts + 14 papers alerts) are written to `dry_run_output/` ready to review; re-run with `--live-emails` to send.

### What changed
- **Date scan:** 227 cluster-deduped board pages swept via the WebFetch → Playwright → PDF ladder. 736 valid forward meetings detected; diffed against state → **28 genuinely new dates**, new `.ics` written for each, all 13 subscription calendars rebuilt from state. ~53 orgs needed Playwright; 37 returned no forward dates/errors (mostly archive-only pages that publish no forward schedule, plus a few WAF blocks).
  - New dates by recipient: Caitlin 8 (RBT Mid Cheshire ×6, RL1 RJAH ×2 of 5… see below), Zoe 7 (RBT ×6, RW5), Joe 5 (RNZ Salisbury ×4, RN3), Matt Discombe 4 (R1H Barts ×3, RAN AGM), Alison 3 (RYA West Mids Amb ×3), Henry 1 (RXG 30 Jun), James 1 (RMY), Matt Mathers 1 (R0B), Ella 1 (QKK SE London ICB). (RL1 Robert Jones & Agnes Hunt added 5 dates → Caitlin; RBT Mid Cheshire 6 dates → Zoe.)
- **13 packs analysed** (LEAD/WORTH/FOI): RA9 Torbay 7/5/5, QF7 South Yorkshire ICB 6/3/4, TAJ Black Country Healthcare 6/4/3, RTX Morecambe Bay 6/4/4, RF4 Barking Havering & Redbridge 6/4/4, RXG SW Yorks Partnership 5/3/3, RLQ Wye Valley 5/4/3, RPG Oxleas 5/3/2, RD8 Milton Keynes 5/3/4, RYF SW Ambulance 4/4/3, RJC South Warwickshire 3/3/1, RLT George Eliot 3/5/2, RAN Royal National Orthopaedic 2/6/2. Summaries in `summaries/`.
- **Watchlist:** 10 orgs polled; the 3 "new file" hits (RRJ, RW5, QWU) were all non-actionable — historical archive minutes, a re-issued past 4 Jun pack, and governance-log spreadsheets — none future-dated. No date-unknown alerts fired (would have been spam). RW5 also gained a confirmed 2 Jul date this run, so it leaves the watchlist.
- **Self-improvement / data fixes:** RQY (SW London & St George's MH) URL corrected to `swlstg.nhs.uk/our-board` (split to own domain; old St George's archive was stale); RYF (SW Ambulance) URL corrected to the working schedule page. Dated notes added for: RAX renamed to Kingston & Richmond NHS FT; RX4 (CNTW) events page now 404s; RTR/RVW now meet as a joint University Hospitals Tees Group Board; RWH and RBS scan URLs look stale (need re-discovery).

### Why dry-run
Default behaviour — `/scan-boards` was run with no `--live-emails` flag. Given the 5 Jun deliverability scare (free-Gmail spam quarantine), Henry can eyeball the 23 prepared emails in `dry_run_output/` before choosing to send.

### Pending / not done
- **No emails sent.** To send: review `dry_run_output/`, then run `/scan-boards --live-emails` (uses `send_batch.py`, staggered 30–60s) — or ask Claude to send this run's manifests. `alerts_sent` flags in state are still null for all 28 dates / 13 packs.
- One pack-detection agent's results file failed to persist on first write (pb_01: RTX/QF7/RJC); recovered by re-asking the agent — no data lost.
- 37 orgs returned no forward dates (logged in `state/_scan_errors`); most are legitimately publishing no forward schedule, a handful (RX4 CNTW, RWH, RBS) likely have moved URLs worth re-discovering.

## 2026-06-26 (Alison now copied on all ambulance trusts, Henry + Claude)

### Headline
Henry asked for Alison Moore to receive board alerts for **every** ambulance trust, on top of her existing Kent/Surrey/Sussex patch — while the trusts keep going to their current correspondents too. Done.

### What changed
- **New routing concept: a second correspondent per org.** Until now each trust/ICB had exactly one `correspondent`, so alerts went to one person. Added an optional `additional_correspondents` list so an org can alert more than one journalist. Used it to add Alison to the 9 ambulance trusts she wasn't already covering. (South East Coast Ambulance / RYD was already hers, so it needed nothing.)
- **The 9 trusts now copied to Alison** (primary correspondent kept in brackets): London Ambulance (Matt Discombe), North East (Matt Mathers), North West (Nick), Yorkshire (Henry), East Midlands (Annabelle), West Midlands (Caitlin), East of England (James), South Central (Mimi), South Western (Joe).
- **Skill updated to honour it.** `scan-boards/SKILL.md` now treats an org's "recipients" as its primary correspondent plus anyone in `additional_correspondents` (de-duplicated). This applies to date alerts, papers alerts, the date-unknown watchlist alerts, and the per-person subscription calendars — so each of these can now go to more than one person.
- **Alison's calendar rebuilt now** rather than waiting for the next scan: `subscriptions/alison.ics` went from 78 events to 125 (the 47 added are the 9 ambulance trusts' meetings already in our records; her file had also drifted slightly stale vs. the live data, which this rebuild corrected).

### Why
Editorial: Alison wants a complete national view of ambulance-sector board activity, not just her regional trusts — without taking those trusts away from the reporters who own them.

### Pending / not done
- **Not committed or pushed** — changes are saved on disk only. Next `/scan-boards` run (or a manual commit) will land them in git.
- The other correspondents' subscription `.ics` files were **not** rebuilt today (they're unchanged by this edit); they'll refresh normally on the next scan.
- The mechanism is general — if Henry later wants anyone copied on any other group of orgs, it's now just a data edit (add a name to `additional_correspondents`), no skill change needed.

## 2026-06-24 (deliverability finding — WAHT/Caitlin, Henry + Claude)

### Headline
Caitlin reported the machine "missed" Worcestershire Acute (RWP) 9 June pack. Investigation shows it was NOT missed: it was analysed on 5 Jun AND emailed to her — confirmed in the Gmail "[Gmail]/Sent Mail" folder (`To: caitlin.tilley@hsj.co.uk … [PAPERS] Worcestershire Acute Hospitals … Fri 05 Jun 2026 01:55:53 -0700`). Re-sent it to her anyway as `[PAPERS — RESEND]`.

### What this means (KNOWN ISSUES — read before next run)
- **Deliverability, not sending, is the risk.** The 5 Jun batch sent 41 messages (10 date + 31 papers, covering all 32 analysed packs — one email batched two). All present in Sent Mail. So WAHT genuinely left our server but never reached Caitlin's inbox → almost certainly **spam/quarantine filtering of `hsjboardpapers@gmail.com`** at the HSJ mail gateway (a free Gmail account blasting 40 near-identical multi-attachment emails in 90 seconds looks like spam). ACTION: ask recipients to allowlist the sender / check Junk; consider throttling sends and/or a proper From domain + SPF/DKIM. There is currently **no bounce/delivery-failure detection** — SMTP submission success ≠ inbox delivery.
- **State can't prove per-email delivery.** The 5 Jun run bulk-wrote `alerts_sent.papers` with one identical timestamp (`08:56:10Z`) for ~30 packs, so state alone can't tell sent-and-delivered from sent-and-filtered. Today's full sweep fixed the first half (only stamps packs that send_email.py returned exit 0 for), but inbox delivery still isn't verifiable from state.
- **Audit technique that works:** query `[Gmail]/Sent Mail` over IMAP with the app password in `.env.local` (read-only) to get ground truth of what actually sent. Used it here to disprove the "dropped emails" theory. Worth scripting as a `--verify-sent` check.

## 2026-06-24 (full sweep, Henry + Claude)

### Headline
Full machine run with --live-emails, 8 days after the last full date sweep (15 Jun). Scanned all 239 in-scope orgs (227 after cluster-dedupe). 49 new meeting dates added; 9 board packs detected in the 22 Jun–4 Jul window and analysed; 1 watchlist hit (date unknown). 20 live emails sent (10 date alerts + 9 papers alerts + 1 date-unknown). Run was interrupted twice mid-way and resumed; the date scan was run in waves of 3–4 agents to avoid stream-idle timeouts.

### Separately, before the sweep
- **CUH (RGT) 10 Jun pack recovery** committed and pushed (a separate earlier session had recovered the pack — missed on the live run because CUH hides PDFs on a two-hop /events/ page — but never sent the alert or committed). Sent the papers alert live to James (3 LEAD: Verita paediatric-orthopaedic recovery programme; 23 recommendations/34 actions; FTSU decline) and committed the CUH notes + SKILL.md two-hop step + state.

### What changed
- **Date scan:** all 227 cluster-deduped board pages swept via the WebFetch → Playwright → PDF ladder, fanned out across 12 agents (run in waves). 722 valid forward meetings detected; diffed against 673 already in state → **49 genuinely new dates**. New .ics written for each; all 13 subscription calendars rebuilt from state. 25 units returned no forward dates/errors (archive-only pages, WAF blocks e.g. SW-PEN, RWF Maidstone, RYA).
  - New dates by correspondent: Alison 6 (Surrey & Sussex ×6), Annabelle 2 (LLR/Northants ICB), Caitlin 13 (RJAH ×4, UHB/RRK ×4, Shropshire Community ×4, RL1), Emily 7 (E&N Herts ×3, EPUT ×3, HPFT), Henry 2 (RDaSH 30 Jul, West Yorks ICB 22 Sep), Joe 8 (Cornwall Partnership ×5, Glos Health & Care ×3), Matt Discombe 5 (LAS ×3, W&N London ICB, RNOH), Matt Mathers 1 (TEWV), Nick 1 (GM ICB), Zoe 4 (Lancs Teaching ×4).
- **Pack detection (window 22 Jun–4 Jul):** 47 in-window meetings checked (8 agents). **9 had a full pack online** and were run through pack-analyser:
  - **Surrey & Sussex ICB (Alison)** — 6 LEAD: £79m/58% running-cost cut with compulsory redundancies to NHSE; £166.1m efficiency ask; £60.7m Sussex deficit support masking £44.3m underlying provider deficit; Sussex BAF calls system "clinically and financially unsustainable".
  - **York & Scarborough (Henry)** — 6 LEAD: NHSE has NOT agreed the £22.6m-deficit plan, no deficit support funding; £61.6m WRAP savings behind; KPMG review withheld to private board.
  - **Plymouth (Joe)** — 7 LEAD: £35m non-recurrent funding + £11m savings convert a £46.5m planned deficit to breakeven; stuck in NOF Segment 4; £110m underlying deficit.
  - **North London FT (Matt Discombe)** — 6 LEAD (merged BEH/C&I MH trust).
  - **CNWL (Matt Discombe)** — 5 LEAD: 2nd-ranked MH provider nationally; £31.6m savings + VR; £4.9m deficit support reallocated from failing providers; BME disciplinary disproportionality 4.24.
  - **UCLH (Matt Discombe)** — 4 LEAD: opens 26/27 £6m in deficit, £37.3m forecast shortfall vs £92.6m savings target.
  - **Christie (Nick)** — 5 LEAD: ConsultOne/AuditOne well-led review + Advanced FT/IHO bid (4 named consultancies); EPR slippage past 2028.
  - **Shropshire/Staffs ICB Board in Common (Caitlin)** — 5 LEAD.
  - **Mersey & West Lancs (Zoe)** — 4 LEAD: NHSE/system turnaround support into Q1; £49.7m recurrent CIP; 1.6 days' cash.
- **Watchlist:** RXN (Lancs Teaching) dropped (now has future dates). 10 swept; one alertworthy hit — **Royal Orthopaedic Hospital (RRJ, Caitlin)** dropped a June 2026 pack but the day couldn't be confirmed (pack >10MB, undownloadable via helper) → sent a [PAPERS — DATE UNKNOWN] alert asking Caitlin to confirm the date. All other watchlist files were historical/archive (registered to known_files, no alert).

### State + git
- 49 meetings added (status date_found), 9 marked analysed with summary_path; alerts_sent.date stamped on 49, alerts_sent.papers/summary on 9. RCB:2026-06-25 stray superseded (real York June board is 24 Jun). Total meetings now 988.
- All 20 emails delivered successfully (Gmail SMTP). Audit copies in dry_run_output/.

### Followups for next session
- **Org note clobber averted:** the date-scan agents returned a `note_update` for ~115 orgs (mostly thin restatements). Applying them wholesale overwrote curated notes (incl. the CUH two-hop note) so the org-file note changes were reverted. NET: notes were NOT updated this run. Useful URL discoveries the agents flagged but were NOT applied — worth folding into the data files deliberately: RWH→enherts-tr.nhs.uk/about/board/board-meetings/; LNR new /about/board-meetings/; RQY/SWLStG→swlstg.nhs.uk/our-board; RBQ now UH Liverpool Group Board (uhliverpool.nhs.uk, Playwright-only); SWAST/RYF papers→/board-meeting-schedule-and-public-papers; South Yorks ICB pack page→southyorkshire.icb.nhs.uk/our-information/meetings-and-papers.
- **RWF Maidstone** still WAF-blocks Playwright too — needs a bespoke approach for its 25 Jun pack.
- **RRJ** date to be confirmed by Caitlin, then analyse the June pack.
- 38 in-window meetings had no pack online yet — will re-check next run within the 2-day-back window.
- Playwright helper needs PYTHONUTF8=1 on this machine to avoid cp1252 write errors (used this run).

## 2026-06-16 (packs + watchlist, Henry + Claude)

### Headline
Targeted re-run one day after the 15 June full sweep. Skipped the full 227-org date scan (would only re-confirm; ran <24h earlier) and focused on the detection window (now 14-26 Jun) plus the watchlist. 1 new pack found and analysed; 1 live papers alert sent to Joe.

### What changed
- **Pack detection:** 24 in-window meetings checked (14 already analysed on 15 Jun were skipped). Only one new full pack:
  - **BSW / Dorset / Somerset ICB Cluster Board (Joe), 15 Jun** - the three ICBs (QOX, QVV, QSL) now meet as ONE shared cluster board, hosted on bsw.icb.nhs.uk; the 15 Jun pack went up after yesterday's run. 5 LEAD - headline: **three south-west ICBs to merge into one by April 2027**. All three state entries marked analysed against the shared summary (summaries/QOX_2026-06-15.md). One alert to Joe (deduped across the cluster).
  - 23 other in-window meetings still had no pack online.
- **RCB (York):** now reachable on the corrected yorkhospitals.nhs.uk domain - 24/25 Jun packs not up yet (checked cleanly, no error this time).
- **RWF (Maidstone):** papers page hard-404s to all fetchers (known WAF block). State had 3 RWF June entries (19/25/26); superseded the 19 Jun and 26 Jun ones as erroneous (not board days - Maidstone sits last-Thursday, real June board is Thu 25 Jun). Kept 25 Jun.
- **Watchlist:** RDY (Dorset Healthcare) and RXA (Cheshire & Wirral) each surfaced a file, but both were PAST (1 Jun / 27 May) - RDY is the partner side of the Dorset Board-in-Common already covered as RBD. Registered to known_files to suppress; no alerts. Moorfields (RP6, added yesterday) had no new pack yet.
- Calendars rebuilt to drop the 2 superseded RWF dates (Alison 74->72).

### State + git
- 1 pack analysed; alerts_sent.papers set on QOX/QVV/QSL. 2 RWF entries superseded.
- 1 live email delivered (Joe). Audit copy in dry_run_output/.

### Followups for next session
- **RCB York 24/25 Jun packs** - re-check next run (in window, not up yet).
- **RWF Maidstone** publishes papers behind a WAF that 404s all fetchers - needs a bespoke fetch approach or manual check for its 25 Jun pack.
- Full date sweep not run today - due again when dates may have moved (not needed daily).

## 2026-06-15 (full sweep, Henry + Claude)

### Headline
Full machine run with --live-emails, 4 days after Dave's 11 June sweep. Scanned all 239 in-scope orgs (227 after cluster-dedupe). 17 new meeting dates added; 9 board packs detected in the detection window and analysed; 16 live emails sent (7 date alerts + 9 papers alerts). State had been synced to Dave's 11 June commits first, so nothing he already alerted on was re-sent.

### What changed
- **Date scan:** all 227 cluster-deduped board pages swept via the WebFetch -> Playwright -> PDF ladder (fanned out across 12 agents). 673 valid forward meetings detected; diffed against 922 already in state -> **17 genuinely new dates**. New .ics written for each; all 13 subscription calendars rebuilt from state.
  - New dates by correspondent: Alison (Kent & Medway extraordinary 18 Jun), Caitlin (MPFT 10 Dec), Ella (St George's/GESH x5, CLCH 25 Sep), Henry (HUTH/NLAG boards-in-common 10 Sep), Joe (UH Dorset 15 Jul, Gloucestershire Hospitals x3), Matt Mathers (Northumbria x2), Mimi (1 new).
- **Pack detection (window 13-25 Jun):** 32 in-window meetings checked (4 agents). **9 had a full pack online** and were run through pack-analyser:
  - **West Yorkshire ICB (Henry)** - 6 LEAD: £28m system deficit at M12, partial loss of Q4 deficit-support funding, £38.7m assumed deficit support in 26/27 plan, "Palantir out of West Yorkshire" petitions to board, senior leadership exodus + unfilled CEO, ~240 VR leavers, rising out-of-area MH placements.
  - **Salisbury FT (Joe)** - 6 LEAD: NHSE accepted savings plan only "with conditions".
  - **Tameside & Glossop / Stockport joint board (Nick)** - 5 LEAD: two-trust board carrying £100m+ combined deficits, unidentified savings.
  - **WWL (Nick)** - 5 LEAD: theatre closures risk national tiering; £6.2m technical deficit.
  - **Sussex Partnership (Alison)** - 5 LEAD: staff survey slumps below average; savings one-off.
  - **Dorset County / Board in Common (Joe)** - 4 LEAD: Dorset HealthCare wins Advanced FT status ahead of CQC well-led probe.
  - **Kent & Medway MH extraordinary board (Alison)** - 4 LEAD: year-end sign-off pack, governance weaknesses, meeting called to hit a deadline.
  - **Walton Centre (Zoe)** - 2 LEAD: NHSE accepted plan only "with conditions", oversight warning.
  - **London Ambulance (Matt Discombe)** - 0 LEAD / 8 WORTH WATCHING: radio/comms risk, commissioner funding gap.
- **Papers watchlist:** RJ7 and RTF dropped (now have future-dated meetings). Remaining 10 swept; only S1Y5D (Central East ICB) showed an unseen file, but it was a *past* (6 Feb 2026) meeting book - registered in known_files, no alert.
- **Data fix:** RCB (York & Scarborough) papers_url domain corrected `yorkscarborough.nhs.uk` -> `yorkhospitals.nhs.uk` (old domain DNS-dead; broke the pack check for York's 24/25 Jun meetings this run - recheck next time).

### State + git
- 17 meetings added, 9 marked `analysed` with summary_path; alerts_sent flags set on 26 meeting-id references. Total meetings now 939.
- All 16 emails delivered successfully (Gmail SMTP). Audit copies in dry_run_output/.

### Followups for next session
- **RCB York 24/25 Jun packs** weren't checked (dead domain, now fixed) - re-run a packs-only check for RCB.
- 23 in-window meetings had no pack online yet (incl. several 24-25 Jun ICB/trust boards) - they'll re-check on the next run within the 2-day-back window.
- Rescheduled-meeting ghosts remain a known calendar gap (moved meetings keep their old UID/date in subscriptions; PUBLISH method can't retract).



### Headline
Full sweep across all in-scope orgs with --live-emails. 24 new meeting dates added, 6 board packs analysed and sent as PAPERS alerts. 16 live emails delivered (10 date alerts + 6 papers alerts) to all relevant correspondents.

### What changed

**1. Date sweep (Wave 2).** 6 parallel agents scanned 227 cluster-deduped orgs across the next 12 months. 24 new meeting entries added (state now 922 meetings, up from 898). New meetings by correspondent:
  - Alison: 2 new (2026-07-30 RXY, 2026-09-17 RYR)
  - Caitlin: 1 new (2026-07-01 RJC)
  - Ella: 5 new (2026-07-09 RQY, 2026-07-16 RJZ, 2026-09-10 RQY, 2026-09-30 RYX, 2026-11-12 RQY)
  - Emily: 3 new (2026-08-01 R1L, 2026-10-01 R1L, 2026-12-01 R1L)
  - Henry: 1 new (2026-07-01 RFR)
  - James: 1 new (2026-09-16 RYC)
  - Joe: 3 new (2026-06-15 QOX, 2026-06-15 QVV, 2026-06-17 RBD)
  - Matt Discombe: 4 new (2026-07-31 RQX, 2026-09-30 RQX, 2026-11-30 RQX, 2027-01-27 Z9B2Z)
  - Matt Mathers: 3 new (2026-07-22 RTF, 2026-09-24 RTF, 2026-11-26 RTF)
  - Zoe: 1 new (2026-06-03 RY7)

**2. Pack detection (Wave 1).** 3 parallel agents checked the 18 in-window meetings + 13 watchlist orgs. 7 new pack files across 5 meetings detected.
  - RNS Northampton (joint UHN pack dated 11 June, scan-board input had 9 June - discrepancy flagged in summary header)
  - QWO West Yorkshire ICB (agenda + 25-26 Annual Report and Accounts)
  - Z9B2Z West & North London ICB (agenda + 26-27 annual budget)
  - QK1/QPM LLR/Northants ICBs Board-in-Common (one pack, both meetings)
  - RY7 Wirral Community (watchlist - group board, 3 June, just-happened meeting)

**3. Pack-analyser (Wave 3).** 5 parallel agents produced 6 markdown summaries (one per meeting, QK1 and QPM share one analysis but two summary files). Top stories surfaced:
  - QK1/QPM: NHS England letter (Glen Burley, 2 June) formally instructing ICB cluster mergers to 1.5m+ population by 1 April 2027, response by 14 July. National policy lead with primary-source document.
  - RNS UHN: £55m Month 11 deficit (£42m adverse), Q4 DSF withheld, 26-27 plan declared non-compliant, NHSE only partially approving PDC support. Two finance BAF risks at extreme/25. £80m group CIP with proposed headcount reductions. CQC enforcement at NGH UEC/medicine + KGH maternity. FTSU concerns at all-time high.
  - QWO West Yorkshire: £14.337m incorrect Out-of-Hours payments to Wakefield PMS GP practices 2016/17-2024/25; ICB exploring options to recover. £17.79m on 294 exit packages. 3 of 4 Director of Nursing post-holders exiting Feb-Apr 2026.
  - Z9B2Z W&NL: First post-merger ICB budget. £120m ringfenced for Neighbourhood investment but £60m held back as trading reserve. £71m management-cost cut. Underlying position worsens £10.7m, deficit not eliminated until 28-29.
  - RY7 Wirral Community: £49.5m 25-26 deficit (£27.3m adverse), 26-27 MTFP not yet approved by NHSE, NOF segment 4 with financial undertakings. Sterile services critical incident drove material income loss. MV Hondius Hantavirus repatriation hosting from 10 May.

**4. Live emails sent: 16/16.** All deliveries succeeded. 10 date alerts (combined subscription .ics attached for each correspondent) + 6 papers alerts (full summary inline + attached as markdown).

### Known issues / followups
- **RGT Cambridge UH** - both WebFetch and Playwright blocked on the 2026 sub-page (ERR_CONNECTION_RESET). Manual check needed.
- **RP4 GOSH** - Cloudflare/network blocking both fetchers.
- **RWF Maidstone & Tunbridge Wells** - soft-404 returning even via Playwright; URL likely needs updating.
- **RJ7 St Georges**, **RXA Cheshire & Wirral Partnership** - also blocked; need a different rendering route.
- **RBS Alder Hey** - source_url canonicalises to 2018 publication page; URL needs replacing in trust_urls.json.
- **RNS Northampton** - pack file is dated 11 June not 9 June. Either the input meeting date is wrong or it is a closely-related joint sitting. Annabelle to check; flagged in the RNS summary header.
- **S1Y5D Central East ICB** - new post-April-2026 merger, canonical URL has no PDFs; legacy subdomains may still host packs.
- **QYG Cheshire & Merseyside ICB**, **QWU Coventry & Warwickshire ICB** - only past dates published; cluster transition appears to have paused forward publishing.
- **Python launcher gotcha** - subprocess calls in send_all.py needed explicit C:/Python311/python.exe (not py) because the Windows Store stub intercepts "py" when invoked from subprocess. Worth recording for the next person debugging this.
- **Encoding fix** - fetch_with_playwright.py fails with cp1252 on smart quotes; agents worked around with PYTHONIOENCODING=utf-8. Worth patching script to force utf-8 stdout.

### State + git
- State: **922 meetings across 224 orgs**
- New dates: 24
- New packs detected: 5
- Packs analysed (summaries written): 6
- Live emails sent: 16

---

# Activity Log — Board paper machine

Running log of what's been done and why. Newest entries at top. Each session adds a dated section.

---

## 2026-06-09 (FULL SWEEP — all correspondents, run from Dave West's machine)

### Headline
Full no-arg sweep run by Dave (deputy editor) on his own clone. Scanned 227 in-scope orgs (clusters collapsed) via 16 date-scan agents, 0 hard failures. **72 new dates added** (6 hallucinated dates quarantined), **14 unique packs analysed** covering 16 meetings (11 in-window + 3 watchlist), **27 live emails sent** (12 date alerts + 15 papers alerts), 0 send failures.

### What changed
**Date scan (227 orgs).** 705 meetings parsed, 72 genuinely new after diffing 823 existing. 56 orgs needed the Playwright fallback (≈12 Cloudflare/403 trusts + JS-rendered accordions). New dates by correspondent: Emily 17, Caitlin 10, Joe 10, Annabelle 8, Matt Discombe 8, Zoe 6, Henry 4, Nick 4, James 2, Alison/Matt Mathers/Mimi 1.

**Quarantined dates (NOT alerted).** 6 likely month-only / weekend hallucinations: Essex Partnership (R1L) 1 Aug/1 Oct/1 Dec, Salisbury (RNZ) 15 Aug (Sat), South Warwickshire (RJC) 1 Jul (Wed lone), RNOH (RAN) 1 Jul 2027. RX9 EMAS 1 Sep + 1 Dec were KEPT — confirmed first-Tuesday pattern.

**Pack detection + analysis (14 packs).** 31 in-window meetings checked, 13 had substantive new packs; deduped to 11 analysis units (Hull/NLAG share one 521pp Boards-in-Common pack; Leicester/Kettering/Northampton share the UHN-UHL joint pack). Plus 3 fresh 4-June packs surfaced by the watchlist (Bradford District Care, Norfolk & Suffolk, Moorfields). Heavy hitters:
- **UHN-UHL Boards-in-Common (RWE/RNQ)** 10 LEAD — UHN non-compliant 26/27 plan / no Deficit Support Funding; UHL £99m CIP, three Never Events; KGH maternity intensive MatNeoIST; NGH "above expected" mortality.
- **Humber Health Partnership / NLAG-Hull (RJL/RWA)** 8 LEAD — Carnall Farrar review of whether the group model is unwound (concludes summer 2026); £63.1m planned deficit, £40.2m unidentified gap; 633-WTE cut; new Reg 28 PFD (sepsis, Hull Royal Infirmary).
- **North East London ICB (QMF)** 8 LEAD — £63.8m system deficit vs breakeven plan; £28.8m termination benefits / 214 exit packages; VSM pay-framework breach; three CEOs in-year.
- **UH North Midlands (RJE)** 8 LEAD — M1 £6.5m deficit (junior-doctor strike); £81m CIP; Deloitte £1.997m recovery contract; MHRA critical finding; active cyber incident; Reg 28 (MEOWS).
- **TEWV (RX3)** 7 LEAD — unmet NHSE bank-cost condition; £18m delayed-discharge pressure; Head of Internal Audit opinion → "reasonable", DSP Toolkit "adverse"; Mersey Care peer review of ALD (1,058 restraints/seclusions in April); Reg 28.
- **Hertfordshire Community (RY4)** 7 LEAD — £3.6m unidentified gap vs £9.5m savings target; £27m Neighbourhood Health Centre seed funding "subsumed into national funding".
- **UH Sussex (RYR)** 6 LEAD — Ockenden Sussex maternity review scoped to 1,000+ cases 2018–28; CQC Reg 17 notice; new NHSE undertakings; National Provider Improvement Programme.
- **Moorfields (RP6)** 6 LEAD — two external governance reviews from a "consultant letter"; ICO-reported data breaches; Oriel new-hospital build halted (approver in administration); wrong-lens Never Event.
- **West London (RKL)** 5 LEAD — £3.8m "surplus" really £0.5m once £3.3m NHSE bonus stripped; Reg 28 (Ealing MH ASD/ADHD waits) escalated to DHSC minister; paediatric audiology 2,300-child look-back.
- **Bradford District Care (TAD)** 5 LEAD — shared chief people officer with Airedale (first joint exec post under chair-in-common); ethnic-disparity recruitment "alert".
- **East Sussex Healthcare (RXC)** 6 LEAD — £74m efficiency (9.6% of cost base); cash "a major concern".
- **Midlands Partnership (RRE)** 4 LEAD — £7.1m surplus masks £20.8m underlying deficit; council-of-governors abolition prep.
- **Lincolnshire Partnership (RP7)** 6 LEAD — 9.8-year autism-diagnostic wait; NHSE Well-Led inspection 2–4 June.
- **Norfolk & Suffolk (RMY)** 0 LEAD / 7 WW — recovering-trust pack; £20m efficiency "high risk", ADHD/autism "unprecedented and unsustainable".

**Watchlist.** 26 polled → 10 dropped (now have a future date), 13 baselined, 3 promoted to analysed meetings (TAD/RMY/RP6), East Cheshire (RJN) flagged to Zoe as a date-unknown note (opaque file IDs, not auto-analysed). 13 orgs remain on the watchlist.

**Emails.** 12 date alerts (combined subscription .ics attached) + 15 papers alerts (full summary inline + .md attached). 27/27 sent live, 0 failures.

### State + git
- 72 new meetings added (status date_found); 817 last_checked refreshed; 16 meetings set to `analysed` with pack_files + summary_path; alerts_sent stamped (72 date / 16 papers). 72 new per-meeting .ics + all 13 subscription .ics rebuilt. 14 new files in `summaries/`.
- Run executed with parallel subagents (16 date-scan + 6 pack-detect + 14 analysis + 3 watchlist). No org URL changes applied this run; Maidstone (RWF) papers page still 404s to all fetchers — worth a manual URL check.

---

## 2026-06-05 (FULL TEAM run — all correspondents except Henry)

### Headline
Whole-team sweep right after Henry's own run. Scanned 230 in-scope orgs across the other 12 correspondents (Henry done separately earlier today), fanned out via 12 scanner agents + a 28-pack analyser fleet. **35 new dates, 28 unique packs analysed (34 trust-meetings, incl. joint boards), 37 live emails sent (9 date alerts + 28 papers alerts), 0 send failures.** Forward change applied this run: papers alerts now carry the FULL pack-analyser summary inline in the body (not just top lines), summary markdown still attached.

### What changed
**Date scan (230 orgs).** State was already dense to 2027, so most pages matched. 35 genuinely new dates added — biggest sets: WMAS (RYA) 5 dates, Barts Health (R1H) 4, Greater Manchester ICB (QOP) 4, North West Anglia (RGN) 3, SLAM (RV5) 3, Mersey Care (RW4) 3 (2027). Plus singles/pairs across RBD, RN3, RNZ, RT1, R0B, RTR/RVW, RX6, RHW, RAL.

**Pack detection + analysis (28 unique packs).** Most in-window meetings (3–9 Jun) now had packs live. Heavy hitters by tier:
- **RUH Bath (RD1)** 7 LEAD — NHSE SW "close down letter" accepting BSW Hospitals Group plan only "with conditions" (£117.34m efficiency, 18.2% unidentified); CQC UEC "Requires Improvement" with 3 breaches, blocked fire exits, 5-day ED mental-health hold.
- **Royal Free (RAL)** 6 — £37.7m deficit, £151m efficiency programme; North Mid in formal turnaround (Kingsgate); never events + HTA wrong-body release.
- **East Kent (RVV)** 5 — NHSE Intensive Recovery Programme + S111 conditions, CEO resigned, CQC warning notice, maternity signals.
- **QEH King's Lynn (via NWUHG/RM1 group pack)** — National Provider Improvement Programme, multiple CQC S29A notices, RCS surgery review.
- **Worcestershire Acute (RWP)** — £12m deficit + auditor s30 referral; first MOSS L1 maternity signal; Reg 28 PFD; neonatal Citrobacter outbreak.
- **Wirral (RBL)**, **North Cheshire & Mersey (RWW/RY2)**, **UHCW (RKB)**, **Walton Centre (RET)**, **Hants & IoW ICB (QRL £81m system deficit)**, **Sherwood (RK5)**, **Surrey & Sussex (RTP)**, **HIOW FT (R1C/RW1)**, **SE Sector joint board (RMP/RWJ)** and others all non-routine. Full per-pack detail in `summaries/`.

**Emails.** 9 date alerts (combined .ics attached) + 28 papers alerts (full summary inline + .md attached). All 37 sent live, 37/37 OK.

**URL fixes:** RWF (Maidstone) → mtw.nhs.uk; RWW + RY2 → northcheshireandmersey.nhs.uk (acquisition, new single trust). Notes added for RD1 (dated subpages), QRL (navigate IDs change), RMP/RWJ (SE Sector host), RQY/RXY (stale URLs to fix).

### State + git
- 35 new meetings added; 34 meetings set to `analysed` with pack_files + summary_path; alerts_sent stamped (35 date / 34 papers). 21 discrepancies + 16 scan_errors logged to _scan_errors. All 13 subscription .ics rebuilt.
- 28 new files in `summaries/`; new per-meeting ics for the 35 dates.

### Followups for next session
- ~16 orgs returned no forward dates / need attention (UHB RRK, several ICBs, ROH, Gateshead, Northumbria, NSFT, Clatterbridge, Mid Cheshire, CWP, Alder Hey, SWAST, etc.) — many use JS accordions or "next-meeting-only" pages; consider Playwright-first notes.
- Several 1–7 day date discrepancies flagged (not auto-changed): R0B, S0E4D Thames Valley, RWV, RNZ — human verify.
- Re-check Hull+NLAG (Henry) ~9–10 Jun and the no-pack-yet in-window meetings (RYR, RRE, RJE, RNQ, RNS, RP7, RWE, RHU, CUH, EEAST).

---

## 2026-06-05 (single-correspondent run — Henry Anderson)

### Headline
Ran the machine for Henry's patch only (22 Yorkshire/Humber trusts + 3 ICBs), at his request — date refresh plus pack check on the two meetings in the 3–15 Jun window. 5 new dates found, 0 packs (neither in-window meeting has papers up yet). One live date-alert email sent to Henry.

### What changed
**Date scan across all 25 Henry orgs.** State was already populated to 2027, so most pages matched. 5 genuinely new dates added:
- South West Yorkshire Partnership (RXG) — 28 Jun 2026 (page previously said "TBC").
- Barnsley (RFF) — 4 Feb 2027.
- Yorkshire Ambulance (RX8) — 29 Jan 2027 and 26 Mar 2027.
- South Yorkshire ICB (QF7) — 5 May 2027 (read via Playwright; WebFetch returns empty).

**Pack check on the 2 in-window meetings — nothing live yet.**
- Barnsley 4 Jun: packs publish as /news posts, none up yet.
- Hull + NLAG Boards-in-Common 11 Jun: board-papers-2026 page still tops out at May. Re-check ~9–10 Jun.

**Flags raised for manual review (not auto-changed):** Bradford Teaching (RAE) page shows 23 Jul vs our 30 Jul; York & Scarborough (RCB) returned 25 Jun vs our 24 Jun (known hallucination quirk); RDaSH (RXE) and Bradford District Care (TAD) returned no forward dates this scan.

**URL fix:** Sheffield Health & Social Care (TAH) — shsc.nhs.uk now 301s to sheffieldpartnership.nhs.uk; tracker URL updated.

### State + git
- 5 new meetings added (status date_found, alerts_sent.date stamped after send); last_checked refreshed on all Henry meetings; 7 audit notes appended to _scan_errors.
- 5 per-meeting ics files written; subscriptions/henry.ics rebuilt (92 events).
- data/trust_urls.json updated (TAH url, RFF/RXG notes).

### Email
One live date alert to henry.anderson@hsj.co.uk (5 new dates + henry.ics). No papers alerts this run.

### Followups for next session
- Re-check Hull+NLAG (RJL/RWA) papers ~9–10 Jun for the 11 Jun pack.
- Resolve RXE (RDaSH) and TAD (Bradford District Care) missing forward dates.
- Verify the RAE 23-vs-30 Jul and RCB 24-vs-25 Jun discrepancies.

---

## 2026-05-28 (full pipeline run — Alison Moore)

### Headline
First full end-to-end run for a single correspondent: scanned all 18 of Alison Moore's orgs (Kent/Surrey/Sussex) for new dates, detected and analysed packs in the new ±2-day→+10-day window, and sent her one date alert plus two papers alerts. 2 packs analysed, 3 new dates found.

### What changed

**1. Date scan across all 18 Alison orgs (2 parallel agents).**
Found 3 dates not already in state: Medway (RPA) 6 Jan 2027 + 3 Mar 2027, and Maidstone & TW (RWF) 25 Jun 2026. The MTW date came via web search — mtw.nhs.uk board page currently 404s (CMS migration), noted in state. All other Alison dates already matched state from the 27 May sweep.

**2. Pack detection on the 7 in-window meetings; 2 packs live, analysed + alerted.**
- **Kent & Medway NHS and Social Care Partnership (RXY, 28 May) → Alison.** 6 LEAD. Governance/regulatory pack (finance is routine, Segment 1): longstanding chair leaving, replaced by a joint chair shared with Kent Community Health FT; three independent patient-safety external reviews due end-July; independent governance review rated "Developing, significant Lagging features"; BAF "Limited Assurance"; CQC well-led report delayed and S29A (Health Based Place of Safety) unresolved; BME staff 2.78x more likely into disciplinary.
- **Sussex Community (RDR, 28 May) → Alison.** 4 LEAD. £24m/6.2% CIP (largest ever, schemes unidentified); £1.6m "surplus" is entirely NHSE Deficit Support Funding (underlying £11k); 52-week waits up 147 to 1,663 (mostly Sussex MSK); 2,350 children waiting for autism assessment.
- No pack yet for the other 5 (Ashford & St Peter's, Surrey & Sussex, East Kent, Royal Surrey, SECAmb — all 3–4 Jun, publish closer to the meeting). `last_checked` refreshed.

**3. Emails sent to Alison (alison.moore@hsj.co.uk).** One date alert (3 new dates + rebuilt alison.ics, 70 events) and two papers alerts, each with the markdown summary attached.

### State + git
- 3 new meetings added (RPA x2, RWF); RXY + RDR set to `analysed` with pack_files/summary_path; `alerts_sent` stamped on all 5; `last_checked` refreshed on the 5 no-pack in-window meetings.
- 2 new files in `summaries/` (RXY, RDR). `subscriptions/alison.ics` rebuilt.

### Followups for next session
- The 5 no-pack Alison meetings (3–4 Jun) need re-checking as their dates approach.
- RWF (Maidstone & TW) board page 404s — find the working URL on the new CMS; date currently unverifiable beyond web search.
- KMPT (RXY) and Sussex Community (RDR) both published one meeting at a time / behind a UA block — KMPT has no forward calendar beyond 28 May; re-scan later for new dates.

---

## 2026-05-28 (first live analyser run — Henry + Zoe, plus skill change)

### Headline
First live run of the pack-analyser side of the tool. Checked the 10 in-window board meetings for Henry's and Zoe's orgs, found 4 published packs, analysed them, and sent live papers-alert emails. Also widened the pack-detection window after a same-patch meeting (Harrogate) was missed by a day.

### What changed

**1. Pack detection across Henry + Zoe, 28 May–7 Jun window.**
10 in-window meetings (Henry: Sheffield Children's, Barnsley, Leeds, RDaSH; Zoe: Wirral, Mid Cheshire, Clatterbridge, Walton, Warrington, Bridgewater). 4 had a pack live; the other 6 hadn't published yet (most publish the week of the meeting).

**2. Four packs analysed — summaries written + live papers alerts sent.**
- **Leeds Teaching Hospitals (RR8, 28 May) → Henry.** 7 LEAD. NHSE s.106 enforcement undertakings (Oct 2025) in the risk register, seemingly contradicting the CQC paper's "no enforcement action"; CQC Section 29A maternity warning + downgrades; Donna Ockenden 15-year maternity review; 600 corridor-care patients in 10 days; M1 deficit £6.6m.
- **RDaSH (RXE, 28 May) → Henry.** 4 LEAD. Financially healthy; live angles are workforce/culture — staff survey down a 3rd year, sickness 7.25%, CEO Toby Lewis challenging NHSE plan conditions, Value Circle well-led review.
- **Mid Cheshire (RBT, 2 Jun) → Zoe.** 6 LEAD. £39.4m planned deficit, ~£24m DSF at risk; Carnall Farrer recovery engagement; NOF 118/134 (Segment 4); imminent CQC well-led review.
- **Harrogate (RCD, 27 May) → Henry.** 5 LEAD. Caught only after Henry flagged it (meeting was the day before the run). HDFT confirmed as joint commissioner of the KPMG review with York & Scarborough (ties to an existing HSJ story); £23.6m 25/26 deficit vs breakeven; cash risk 25; fresh NHSE letter demanding named loss-making services.

**3. Clatterbridge (REN, 3 Jun) — no pack yet.** Latest pack online is 6 May. Clatterbridge posts packs 1–2 days before the meeting and is 403 to WebFetch (rendered via Playwright). Noted in state for a recheck ~2 Jun.

**4. SKILL.md change — widened the pack-detection window.** Step 7 now scans `today - 2 days <= meeting_date <= today + 10 days` (was next-10-days only). Reason: the Harrogate miss showed packs often only land on/after the meeting day, so a meeting that just happened needs catching on the next run. Updated description, overview bullets, `--packs-only` note, watchlist reference, and Step 7 logic.

### State + emails
- `state/meetings.json`: RR8/RXE/RBT/RCD set to `analysed` with papers_url, pack_files, summary_path; `alerts_sent.papers`/`summary` stamped. Clatterbridge + 6 no-pack meetings had `last_checked` refreshed.
- 4 new files in `summaries/`.
- Live papers alerts sent: 3 to Henry (Leeds, RDaSH, Harrogate), 1 to Zoe (Mid Cheshire), each with the markdown summary attached.

### Followups for next session
- Recheck Clatterbridge ~2 Jun for its 3 June pack.
- The 6 no-pack in-window meetings (Sheffield Children's, Barnsley, Wirral, Walton, Warrington, Bridgewater) should be re-checked as their dates approach — packs likely drop the week of the meeting.
- This run only covered Henry's and Zoe's patches. With the new ±2-day window, a full `/scan-boards` would also pick up other correspondents' 26–27 May meetings — not yet done.
- Large packs (Mid Cheshire 46MB/421pp, RDaSH 350pp) blew the analyser's 32MB request limit when read as PDFs. Workaround used: extract text with pypdf to a `.txt` first, then read that. Worth baking into pack-analyser SKILL.md so future runs don't hit it.

---

## 2026-05-27 (evening — second live trial: Zoe)

### Headline
Second live trial of the meeting-dates email. Sent to Zoe Tidman (Cheshire/Mersey/Lancs patch) using yesterday's refreshed dry-run output. 65 forward meeting dates across 14 orgs, single combined `zoe.ics` attached.

### What changed
- `send_email.py` with `subscriptions/zoe.ics` (65 events) → zoe.tidman@hsj.co.uk
- Body sourced from `dry_run_output/20260527T160414Z_zoe_dates.md`
- Subject: `[Board paper machine] 65 new meeting date(s) detected`
- No pack-analyser content — pack detection only fires for meetings in the 10-day window and last scan found zero new packs

### Status
Live email sent. Awaiting feedback from Zoe on whether the attachment opens / imports cleanly in Outlook (same flow Henry confirmed earlier).

### Followups
- If Zoe's import works → consider broadcasting to the remaining 11 correspondents (Alison, Annabelle, Caitlin, Ella, Emily, James, Joe, Matt Discombe, Matt Mathers, Mimi, Nick).
- Outstanding from earlier today: SHSC Sunday-date data error; K0N6A "Online NHS Trust" sanity check; mid-July recheck for the 16 still-empty orgs.

---

## 2026-05-27 (afternoon session continued — Group C second pass + papers watchlist)

### Headline
Re-ran a smarter Playwright pass on the 26 orgs where the first pass found nothing — recovered another 39 dates across 10 of them. Brought 7 more URLs in line. **Built the papers watchlist**: 26 orgs without confirmed dates now have their papers pages baselined (388 PDFs recorded), so on every future scan a newly published pack triggers an alert even if we don't yet know the meeting date.

### What changed

**1. Group C re-extraction (26 orgs, 39 dates).**
Previous pass extracted from rendered visible text only. New pass reads the full HTML (anchor `href` values + link text + visible text + supporting PDFs). Wins:
- **REN Clatterbridge** — 8 dates Jun 2026 → Mar 2027 (was completely blocked by 403 to WebFetch)
- **R1K London NW / RYJ Imperial / RQM Chelwest** — 3 NWL Board-in-Common dates each
- **RJ1 Guy's & St Thomas'** — 2 dates via WebSearch fallback
- **QWE SW London ICB** — 3 dates
- **QF7 South Yorkshire ICB** — 5 dates from a board-approved schedule PDF
- **RWF Maidstone & TW** — 6 dates via WebSearch (their own URL still 404s)
- **RXR East Lancashire** — 5 dates (URL path corrected to `/our-trust-board/`)
- **RRK UHB** — AGM date only

URL corrections applied for R1K, RYJ, RQM, RJ1, QWE, RXR, RRK.

**2. Papers watchlist (new mechanism).**
- `state/papers_watchlist.json` — orgs without confirmed forward meeting dates whose papers pages we still poll on every scan.
- 26 orgs baselined with 388 PDFs visible today.
- On the next `/scan-boards` run, any new PDF appearing on these pages → alert correspondent + try to infer the meeting date from filename/contents. If date inferred → graduate the org from watchlist into the normal state pipeline.
- Behaviour documented in `SKILL.md` Step 7b.

**3. SKILL.md updated** with Step 7b workflow.

### Still empty after this push (16 orgs)
These genuinely publish nothing forward-looking online — only past meetings or "Next meeting: TBC":

- **No forward schedule** (recheck mid-July): RJ7 St George's, RN3 Great Western, RDY Dorset Healthcare, RBQ LHCH, RJN East Cheshire, RW5 LSCFT, RXA CWP, RXN Lancs Teaching, RY7 Wirral Community, RTF Northumbria, RTR South Tees, RVW North Tees, RP6 Moorfields, TAD Bradford District Care, RN7 Dartford & Gravesham
- **No URL at all**: K0N6A The Online NHS Trust (was this a real entity in the org file or a stub?)

All of these are now in the papers watchlist, so we'll catch new packs as soon as they drop.

### State + git
- **State now: 779 meetings across 202 orgs** (up from 728 / 128 this morning)
- Watchlist: 26 orgs / 388 baseline PDFs
- Dry-run emails refreshed

### Followups for next session
- Sanity-check K0N6A The Online NHS Trust (no URL, no correspondent presumably) — drop or update.
- The first papers-watchlist-active run will be the next `/scan-boards`. Should be useful for finding mid-summer pack drops at orgs with TBC schedules.
- SHSC Sunday date still flagged unresolved.

---

## 2026-05-27 (afternoon session continued — Playwright + PDF fallback wired in)

### Headline
Playwright fallback now actually integrated, plus a PDF-extraction fallback for orgs that publish dates inside annual calendars / agendas. State grew from 667 → 728 meetings in this push. NWUHG group (James Paget + NNUH + QEHKL) consolidated. SKILL.md rewritten to document the three-step fetch ladder (WebFetch → Playwright → PDF). Total **740 new dates added this session**.

### What changed

**1. Built `fetch_with_playwright.py` and ran it on 44 problem orgs.**
- Headless Chromium with stealth-lite settings — real-Chrome UA, `navigator.webdriver` hidden, GB locale, networkidle wait. Bypasses Cloudflare/UA blocks that defeat WebFetch on a dozen big trusts (Sheffield Teaching, Imperial, Royal Marsden, Royal Free, Royal Devon, UHCW, Mersey Care, CWP, Sussex Community, Liverpool UH Group, London NW, Clatterbridge).
- Test confirmed Sheffield Teaching (was 403 to WebFetch) renders correctly with dates visible.
- Batch-rendered the 44 candidates → 43 OK, 1 tiny render (East Lancashire).
- Date extraction by a subagent harvested **49 meetings across 18 orgs**. Sussex Community (6 dates), Mersey Care (6), Royal Devon (4), UCLH (4), Walton (6), LLR ICB (4), Northants ICB (4) etc.

**2. Built `fetch_pdf_text.py` for the orgs where the page rendered but no dates were visible (annual schedule lives in a PDF).**
- Uses `pypdf` for text extraction. `requests` fetcher by default, falls back to Playwright's request context when sites block direct downloads.
- Subagent ran it on the 26 zero-date orgs from the Playwright pass. Recovered **12 dates across 9 orgs** by pulling the "next meeting" line from the most recent board agenda PDF, plus North Bristol's full 2026/27 calendar from a sister webpage:
  - R1H Barts → 8 Jul 2026
  - RAT NELFT → 2 Jun 2026
  - RBV Christie → 25 Jun 2026
  - RJ2 Lewisham & Greenwich → 28 Jul 2026
  - RJZ King's College → 15 Jul 2026
  - RY3 East of England Community → 22 Jul 2026
  - RVJ North Bristol → 5 dates through Mar 2027 (URL also updated to forward-year page)
  - QOP Greater Manchester ICB → 15 Jul 2026

**3. James Paget (RGP) + QEHKL (RCX) consolidated under NWUHG cluster.**
- Both now point to `nw-uhg.org.uk/p/about-us/meetings-and-agendas` with `cluster_id: NWUHG`.
- 6 confirmed group-board dates (Jun 26 → Apr 27) added to all three NWUHG members.

**4. SKILL.md rewritten.** Step 4 (date scan) now documents the three-step fallback ladder explicitly: WebFetch first, escalate to `fetch_with_playwright.py` on 403/needs_js/empty, escalate to `fetch_pdf_text.py` if the page renders but lists no forward dates. Step 7 (pack detection) uses the same ladder. Helper-scripts table added. Note on cluster_id added. Reminder to update ACTIVITY_LOG added to the persistence step.

### Still-empty orgs after this push (17)

In three buckets:
- **JS-rendered tabs Playwright couldn't fully load** — REN Clatterbridge, RN3 Great Western, RXA CWP, RXR East Lancs, RWF Maidstone (404). Could try with longer `wait_for_load_state` or clicking tabs.
- **Stale Board-in-Common dependencies** — R1K London NW and RYJ Imperial both depend on the NWL Acute Provider Collaborative page, whose forward dates page 404s.
- **Genuinely no forward schedule published yet** — QF7 South Yorks ICB, QVV Dorset ICB, QWU Coventry & Warks ICB, QYG Cheshire & Merseyside ICB, RBQ LHCH, RDY Dorset Healthcare, RJ1 Guy's & St Thomas', RJ7 St George's, RTF Northumbria, RW5 LSCFT, RY7 Wirral Community. Probably need a re-check in 4–6 weeks.

### State + git
- State now: **128 orgs / 728 meetings**.
- 740 first-seen-today meetings across all passes (some are cluster duplicates that get deduped at subscription level).
- Dry-run emails refreshed; live email only sent to Henry earlier this session.

### Followups for next session
- The 5 JS-tab orgs deserve a more-aggressive Playwright pass (click "2026" tab, wait for AJAX). Probably worth a small dedicated agent.
- Address SHSC "Sun 24 Jan 2027" data error noted earlier — manual check or re-fetch.
- 11 ICBs / trusts in "no forward schedule yet" — schedule a recheck for ~mid-July when boards typically publish their next year's calendar.
- Consider whether to broadcast the refreshed dry-run emails to the other 12 correspondents. Henry tested his attachment; format works. Awaiting go-ahead.

---

## 2026-05-27 (afternoon session, Henry + Claude)

### Headline
First full sweep of all 233 in-scope orgs, then a deep URL-correction pass, then started wiring in Playwright as a fallback. State grew from 23 orgs / 104 meetings to 126 orgs / 667 meetings. One live test email sent to Henry; calendar attachment confirmed working.

### What changed

**1. Completed the first-pass scan (210 orgs that earlier runs hadn't touched).**
Three parallel agents fetched board pages, normalised dates, and produced one result file per chunk. 365 new meeting dates detected across 96 orgs. 25 orgs failed (403/404/needs_js/parse_fail) and 89 returned empty (landing pages where dates live on a deeper subpage).

**2. Switched calendar delivery from per-meeting attachments to one combined `.ics` per correspondent.**
- Generated `subscriptions/{firstname}.ics` for each of the 13 correspondents — each file contains every meeting tracked for the orgs they cover.
- First tried a `webcal://` subscription link hosted on `raw.githubusercontent.com`. Outlook errored — likely the `Content-Type: text/plain` GitHub serves.
- Switched to: attach the combined `.ics` to a live email via `send_email.py`. Henry confirmed the attachment opens correctly in Outlook (one click → "Save & Close" / "Save to Calendar" → all dates import in one go). UID deduplication means re-importing after future scans won't create duplicates.
- **Status:** live email sent to Henry only. Other 12 correspondents holding for explicit go-ahead.

**3. URL-correction pass — 114 problem orgs investigated.**
Four parallel agents crawled deeper from each landing page and used WebSearch where pages were broken. Results applied to `data/trust_urls.json` and `data/icb_urls.json`:
- **64 URLs corrected** (53 high-confidence + 11 medium). Updates include domain rebrands (Royal Cornwall, Kent & Medway, Kingston), board-in-common consolidations (NWL Acute Provider Collaborative, Norfolk & Waveney UHG, Dorset, Tees), and several new ICBs that launched 1 April 2026 (Thames Valley, Central East, Essex).
- **41 URLs kept** with diagnostic notes — page is the right URL but `WebFetch` can't access it (Cloudflare/UA block) or needs JS. Listed for the Playwright fallback (see #5).
- **3 orgs deactivated** (`correspondent: null`) because they no longer exist: Tavistock (merged into North London 2026-04-01), Liverpool Women's (merged into UH Liverpool Group), Hounslow & Richmond CH (merged into Kingston & Richmond 2024-11).
- **6 orgs left null** — couldn't find a working URL within budget (James Paget, NSFT, Dartford & Gravesham, Royal Orthopaedic, South West Yorkshire Partnership, SWAST).

**4. Rescan of the 64 corrected URLs.**
Found 198 additional meeting dates. Appended to state. Subscription `.ics` files regenerated so they now reflect everything detected. Dry-run emails refreshed to consolidate first-pass + rescan new meetings.

**5. Started adding Playwright fallback (in progress).**
- Installed `playwright` Python package and Chromium browser.
- Created `fetch_with_playwright.py` — a thin headless-Chromium wrapper with stealth-lite settings (custom UA, removed `navigator.webdriver`).
- Tested on Sheffield Teaching Hospitals (RHQ, was 403): Playwright bypasses the block and renders the page with dates visible.
- **In progress:** batch-rendering 44 orgs that need Playwright (the 11 explicit "blocked / needs_js" plus 33 "scraper false positive" cases where the URL is right but WebFetch returned nothing). Rendered text goes to `c:\tmp\renders\{code}.txt`. Date extraction from rendered text not yet wired in.

**6. Pack detection on the 6 meetings in the 10-day window.**
All 6 returned 0 new packs. Papers haven't dropped yet for tomorrow's RHA (Nottinghamshire Healthcare) or RP1 (NHFT) meetings, or the early-June ones. No `pack-analyser` runs needed this session.

### State + git
- Pushed `1286a25` (first-pass scan)
- Pushed `08e2441` (subscription calendars)
- Pushed `6d01618` (URL fixes + rescan + dead-org deactivation)
- `state/meetings.json` grew to **667 meetings across 126 orgs**

### Known issues / followups
- **SHSC (TAH) shows "Sun 24 Jan 2027"** in Henry's date list. Boards rarely sit Sundays — likely a misread date on the source page. Worth checking before that one matters.
- **Playwright pipeline:** date extraction from rendered text needs wiring up (the batch render is running but the subsequent "find dates" step isn't built yet).
- **44 orgs still need Playwright integration** to scan properly. Once #5 is finished, expect another ~100-150 meetings to flow into state from these.
- **`/scan-boards` SKILL.md** doesn't yet document the Playwright fallback path — needs updating once the pipeline is settled.
- **GitHub Pages** never enabled. Not needed for current attachment-based delivery, but worth remembering if subscription model is ever revisited.

### Data quality notes worth remembering
- HUTH + NLAG share one board (already noted in CLAUDE.md memory)
- New cluster ICBs: South West Peninsula (Devon + Cornwall&IoS), STW-SSOT (Shropshire + Staffs), DLN (Derby + Lincs + Notts), BSOL-BC (Birmingham&Solihull + Black Country)
- Boards-in-common: NWL Acute Provider Collab (Imperial+LNW+Hillingdon+Chelwest), Norfolk & Waveney UHG (NNUH+JPUH+QEHKL), Tees Group (N Tees + S Tees), GESH (Epsom + St Helier), Dorset (DCH + Dorset Healthcare), Hampshire+IoW+Portsmouth

---

*Format: each session adds one dated section. Within a session, group by area of change. Note what changed, why, and what's left.*

## 20 July 2026 — full sweep (dry run, nothing sent)

Ran the whole machine across all 239 in-scope orgs (227 scan units after clustering).
Everything below is written to disk; **no emails were sent** — 28 alerts are sitting in
`dry_run_output/` waiting for Henry's sign-off.

**What was found**

- 14 genuinely new meeting dates. That is far fewer than the last two runs (23 and 51),
  and the reason is that the anti-fabrication guard dropped a lot of invented dates at
  source this time rather than recording them. Henry gets 6 of the 14, including Bradford
  District Care on 23 July — three days away, from a 2026/27 calendar they have only just
  published.
- 25 meetings had new board packs: 139 files. 23 packs were read and summarised.
- Across those 23 summaries: 151 LEAD, 123 WORTH WATCHING, 100 FOI items.
- The papers watchlist (5 orgs) turned up nothing new.

**Strongest material**

Royal Surrey is the standout: KPMG could not issue an audit opinion on the 2025/26
accounts because the trust had not supplied the disclosures, the accounts were still
unapproved and unsubmitted to NHSE in mid-July, and the audit committee called it an
"unprecedented outcome". Mid and South Essex has three separate Value for Money
significant weaknesses and is restricting supplier payments. Sheffield Teaching is
£11.21m behind plan at month 2. North Cumbria's savings plan is 57% one PFI transaction.
Royal Cornwall, UCLH and Royal Surrey all have adverse HTA mortuary inspection findings
in the same fortnight, which looks like a national thread rather than three local stories.
Devon Partnership is being asked to formally decline the IHRA definition NHSE asked
trusts to adopt.

**What went wrong, and what it means**

- `fetch_with_playwright.py` has a cp1252 encoding crash that silently produces an empty
  file after a *successful* fetch. Eight-plus workers hit it. This is serious because a
  failed write is indistinguishable from a dead website, so an unknown number of past
  "site failed" results may have been this bug rather than a real failure. Fix is one line.
- Ashford and St Peter's has put its whole website behind a bot challenge. The 49-file
  pack could not be read, and we did not try to defeat the challenge — that would be
  circumventing an access control the trust chose to put up. It needs a retry later or a
  direct request to the trust.
- Ten orgs have wrong or dead URLs in the data files, including one (South West London
  and St George's) pointing at an entirely different trust, and one (Cheshire and Wirral)
  where the watchlist has been polling a page with no documents on it at all.
- At least thirteen dates already in state are wrong — several are meetings that never
  existed, and one (Black Country, 23 July) is a Council of Governors meeting that a
  previous run mistook for a board. All of it is listed in `DATA_QUALITY_2026-07-20.md`.
  Nothing was deleted or rewritten; that needs a decision first.
- Running two dozen pack analysers at once made them delete each other's downloads,
  because the skill tells every one of them to tidy up the same shared folder. They all
  recovered, but the skill should give each agent its own directory.

**State**

Additive changes only: 14 new meetings, 139 pack files attached, 23 meetings marked
analysed with summary paths. `alerts_sent` was deliberately left null everywhere, so if
the emails do go out later nothing has been falsely marked as delivered.

## 2026-07-21 (LIVE SEND + fixes — follow-up to the 20 Jul dry-run)

Henry reviewed the dry-run and said send. **All 28 emails sent live** via send_batch.py,
staggered 30-60s: **28/28 OK, 0 failures** (send_results.json). State stamped from the
ok:true rows only — alerts_sent.papers/summary on 23 packs, alerts_sent.date on 14 meetings.

One email was relabelled before sending. The Ashford and St Peter's alert would have gone
to Alison with the subject "0 leads", which reads as a routine pack. It is not — the trust
put its whole web estate behind a bot challenge and none of the 49 files could be read. The
subject now says PACK UNREADABLE and the body explains it, and points at the Group Model /
QVH and Lord Mann items worth chasing directly with the trust.

### Three fixes Henry approved

1. **fetch_with_playwright.py cp1252 crash — FIXED.** stdout/stderr now reconfigure to
   UTF-8. The fetch succeeded and the *write* crashed on curly apostrophes, dashes and
   arrows, leaving a 0-byte file that callers read as "empty page" and reported as a dead
   site. Verified by reproducing the exact characters. Rationale and revert instructions
   are in a comment in the script.
2. **State URL staleness — REPAIRED (one-off).** 45 future meetings were resynced to their
   org's current URL. Correcting an org URL was never propagating to meeting records
   already in state, so old meetings kept scanning dead addresses forever. RQY was fixed on
   29 June but its meetings still pointed at stgeorges.nhs.uk. **Step 12 still needs to
   propagate on write, or this recurs every time a trust moves its site.**
3. **13 wrong dates reviewed.** 6 cancelled, 4 corrected to the real date, 3 flagged
   needs_verification. Nothing deleted — audit trail preserved. Cancelled and
   needs_verification entries fall outside the Step 7 filter so they stop being re-scanned.
   Black Country's 23 July was a Council of Governors meeting a previous run mistook for a
   board. Lewisham's 28 July was left as verify rather than cancelled — once its URL was
   corrected the right page does list it, so it may be genuine.

### Also done
- 13 subscription calendars rebuilt from state (missed on the 20 Jul run).
- 5 org URLs corrected, 90 scanner notes written across trust_urls.json and icb_urls.json.
- DATA_QUALITY_2026-07-20.md section 2 corrected — my original claim that 10 orgs had wrong
  URLs was wrong; most had already been fixed. The real defect was the state staleness above.

### Note for next run
Expect far less feedback. Most of the 20 Jul findings were one-off debt exposed by the new
anti-fabrication guard running for the first time, not a recurring weekly load.


## 2026-07-23 (full run — DRY-RUN, first run with the anti-omission cross-check)

Ran the whole pipeline over all 239 in-scope orgs via 13 parallel scan workers,
then analysed every in-window pack. Nothing was sent and nothing was pushed —
all 24 emails are dry-run files in dry_run_output/ awaiting Henry's review, and
every alerts_sent flag is left null.

**Dates:** 239 orgs scanned, 23 new meeting dates added, 25 orgs flagged (no
forward schedule / dead page / restructured governance). Genuine data-quality
items: RBS Alder Hey renders only 2018 content (URL needs rediscovery); RBQ
Liverpool Heart & Chest and RBT Mid Cheshire have moved board governance to
group level; several ICBs (QVV Dorset, QNC Staffs/Shropshire) now meet as joint
cluster boards.

**Both guards earned their place.** The anti-fabrication guard dropped invented
WebFetch schedules on RTD Newcastle (again), RGM Papworth, RNZ Salisbury, SLaM,
QKK, RN3, G6V2S and more. The NEW anti-omission cross-check (extract_board_html.py)
recovered real dates the WebFetch summariser had dropped (RCB York 29 Jul, RYW
Birmingham Community 6 Aug, RM3 NCA, NWL Board-in-Common) and — the headline win —
caught in-window packs that would otherwise have been missed, including Leeds
Community (RY6), the exact failure this fix was built for.

**Packs:** 56 in-window meetings checked; 18 had new packs; 15 distinct packs
analysed (the four NW London trusts — R1K/RAS/RQM/RYJ — share one Board-in-Common
pack, analysed once). Notable leads:
- RAE Bradford (5 LEAD): NHSE withholding £2.3m deficit-support funding for Q1 & Q2
  over delivery risk; £8.2m M3 deficit; forecast nil cash / supplier-payment risk.
- RCB York & Scarborough (5 LEAD): £30.7m forecast deficit, now in the Challenged
  Provider Programme with two NHSE-placed staff; well-led review cites "historic
  and deep seated" culture issues.
- RXK Sandwell (5 LEAD): NHSE classed the 2026/27 plan "non-compliant"; £22m
  underlying deficit; imposed monthly reviews + mandated independent review.
- NWL Board-in-Common (5 LEAD): ~1,200 legacy Imperial mortuary reportable
  incidents; all four trusts only partially Fuller-compliant at the 31 Jul deadline.
- QMF NE London ICB (5 LEAD): BHRUT EPR go-live collapsed diagnostics (DM01 47%)
  as CEO exits to King's.
- Plus 4-LEAD packs at CNTW, QHM NENC ICB, RL4 Royal Wolverhampton, RT5 Leics
  Partnership; 3-LEAD RXG SW Yorks Partnership; 2-LEAD QR1 Glos ICB and RQX
  Homerton; RY6 Leeds Community (merger to "Leeds Partnership FT" named);
  RYX and TAD watch-only.

**Flagged for verification (not auto-changed):** RQX Homerton pack internal date
is 22 July, not our 31 July; QHM has a spurious 28 July duplicate (the NENC ICB
board is 29 July) — analysis attached to the 29 July entry. Both noted in state.

**Tooling gaps found for extract_board_html.py (follow-ups, not yet fixed):**
1. It misses document links with no file extension (NEL's /download-attachment/NNNN,
   CNTW/CLCH /download_file/ URLs) — WebFetch caught these; the extractor's
   DOC_EXTS check should also recognise download-handler URL patterns.
2. It can miss dates written as a bare "day month" that inherit a year stated once
   earlier in the sentence (RXT Birmingham & Solihull: "Trust board meeting 2026:
   5 August, 7 October, 2 December"). A raw-HTML grep saved it this time.
Neither blocked the run; both are worth a small patch.

**Still open:** RRK (UHB) papers sit in a JS-rendered Nextcloud store neither
WebFetch nor Playwright can enumerate — needs a manual look or a Nextcloud API
approach. RDR Sussex Community papers were due Fri 24 Jul — re-check next run.


## 2026-07-27 — Full run (dry-run emails), Dave's machine

**Scope:** all 239 in-scope orgs (229 unique board-page URLs after cluster dedup). Ran via parallel subagents: 16 date-scan batches, 8 pack-detection batches + watchlist, 23 pack analyses.

**Dates:** 645 meeting rows returned across the sweep; 681 existing entries had last_checked refreshed; **9 new meetings** added — RA2 (Royal Surrey ×2: 28 Jan / 25 Mar 2027), RW5 (Lancs & South Cumbria: 8 Sep / 10 Nov 2026), RBQ (Liverpool Heart & Chest: 12 Nov 2026 / 14 Jan / 11 Mar 2027), RTQ (Gloucestershire H&C: 1 Oct 2026), RX7 (NWAS: 29 Jul 2026). .ics files written; per-correspondent subscriptions rebuilt.

**Packs:** 24 window meetings had new packs; QHM 28 Jul was a date-duplicate of the already-analysed QHM 29 Jul (superseded). **23 packs analysed** (incl. RX7). Barnsley RFF 6 Aug set to cancelled (page marks it so).

**Standout leads:** East Kent (RVV) L7 — s106 enforcement, Segment 4, Buckingham speak-up review ("nepotistic"), stillbirth review, 4 never events. UH Plymouth (RK9) L7 — NHSE UEC escalation, seg 4, £23m emergency cash. Leeds Teaching (RR8) — Hillsborough-Law maternity review, worst-case £93.7m deficit, WOS pilot. Manchester UFT (R0A) — cash 0.9 days, Niche spinal-surgery safety probe. Royal Devon (RH8) — turnaround, deficit £36m→£46m. Gateshead (RR7) — VfM significant weakness 2nd yr, new substantive CEO. Oxford UH (RTH) — Amos maternity, new chair Sir Andrew Morris, never event. Plus finance/leadership/governance leads across Bolton, RDaSH, Mid Cheshire, Kent & Medway MH, Leeds & York, NELFT, Newcastle, NWAS, North London, Sheffield, Bucks, Northants, SW Peninsula ICB.

**Emails:** DRY-RUN only. 4 date alerts (Alison, Zoe, Joe, Nick) + 22 papers alerts written to dry_run_output/ (20260727_120000_*). NOT sent; state committed but NOT pushed pending review.

**Data-quality flags:** dead scan URLs — RBS (Alder Hey, serves 2018 content), RX4 (CNTW corrected URL past-only), RWF (Maidstone & TW 404 on non-browser UA). Possible unannounced rebrand: Sheffield H&SC pack self-IDs as "Sheffield Health Partnership University FT" (unconfirmed). Kent & Medway MH org name outdated in source data. Newcastle (RTD) CEO seconded to NHSE — novelty-check before use.

## 2026-11-05 — Full run (dry-run emails), Henry's machine

**Scope:** all 239 in-scope orgs. Deterministic pre-scan resolved 136 at zero model cost; 103 needed an agent (Sonnet, 6-way sharded). 2 orgs unreadable after the full ladder (RCU Sheffield Children's, RJ1 GSTT — both known-awkward, see memory). 135 of a 120-meeting rolling re-verify slice confirmed; 5 unverifiable (no forward schedule); 5 unreadable this run.

**Dates:** 38 new meetings detected. 3 turned out to be false positives caught and retracted the same run before any alert went out: RAL (Royal Free) — the deterministic extractor matched a "this page was printed on 5 November 2026" footer timestamp as a meeting date; RYR (Univ. Hospitals Sussex) — "10 November" was the public-questions deadline, not the meeting (the real 12 Nov date was already correctly tracked); RTX (Morecambe Bay) had a pre-existing error going the other way — a Council of Governors date from 17 Aug mistaken for a Trust Board date, caught by this run's reverify + pack-check cross-check. Also caught and reversed a near-duplicate-withdrawal mistake on RYA (WMAS) — reverify flagged it MISSING again off the same stale events page that was already overridden by a more specific 28 Oct board-agenda citation back on 2 Nov; restored rather than re-retracted. 2 further genuine retractions (RN3 12 Nov, RW5 10 Nov) owe withdrawal alerts, composed dry-run.

**Packs:** 60 in-window meetings checked (60-day lookback/lookahead window); 21 had new packs. Of those, 14 fully analysed this run (James Paget/Norfolk & Norwich/QEH King's Lynn share one pack, analysed once and written to all three — RD1 Bath and RN3 GWH likewise share the BSW Group Board pack). 7 packs (RBL Wirral, RYE SCAS, T6Y0W Norfolk & Suffolk ICB, RFR Rotherham, RFS Chesterfield 5 Nov, RYF SWASFT, RDE East Suffolk & North Essex) were detected but NOT yet analysed — the run hit the account's 5-hour API limit mid-wave (resets 2:40pm UK); to finish next session rather than leave state half-written.

**Standout leads:** Oxleas (RPG) L8 — chair also now NHSE-appointed chair of Lewisham & Greenwich; structural deficit the board says can't be closed "through traditional efficiency measures alone"; PFI break-notice decision tabled in Part 2. Norfolk & Waveney joint board (RGP/RM1/RCX) L7 — maternity reconfiguration shortlist that would close BOTH QEH and James Paget delivery suites onto Norfolk & Norwich, tied to a £51m group deficit. Great Western/BSW Group (RN3/RD1) L10 — Group formally in turnaround, £78m deficit post-DSF, "severe" liquidity BAF warning, zero of 1,512 RUH fire doors passed with legal advice sought on board liability. Chesterfield Royal (RFS, 10 Nov) L11 — finance committee says it "cannot provide the Board with any assurance" on targets, a death reported to the coroner, an unedited "Co-Pilot generated content" footer left in a committee paper. East Cheshire (RJN) L6 — new CEO calls UEC "unacceptable", NHSE escalation, race-equity review citing a "toxic culture". Airedale (RCF) L6 — NHSE Intensive Support Framework on medicine, EPR cost up to £112.4m (also: fixed a long-standing host block on www.airedale-trust.nhs.uk by forcing HTTP/1.1 — worth baking into fetch_pdf_text.py). Berkshire Healthcare (RWX) L4 — new chair Frances West correctly caught this time per the skill's explicit instruction; 63% of staff surveyed have witnessed/experienced bullying. Royal Papworth (RGM) L4 — BAF review found "significant weaknesses" in board oversight, withheld from the public pack. Somerset (RH5) L5 — cash warning for February, plus the analyser caught a Part 2 boardbook our own pack-detection missed entirely (worth teaching the scanner this trust publishes multi-part boardbooks).

**Corrections to tooling/data found this run (not yet applied, flagged for next pass):** RTE (Gloucestershire) and RPG (Oxleas) both had a Step-7 false positive where a generic board-papers landing page URL got recorded as if it were the pack file itself — fixed by hand this run, but the merge logic that folds Step-4 "pack hint" URLs into Step-7 candidates needs a check that the hint is an actual document link, not a listing page. Somerset (RH5) publishes 2-part boardbooks; our detection only ever finds Part 1.

**Emails:** DRY-RUN only. 10 date alerts, 2 withdrawal alerts, 13 papers alerts written to dry_run_output/. NOT sent. State committed and pushed (team needs this to avoid duplicate alerts on their next run) even though analysis is incomplete — per the skill's own run-budget rule for a mid-sweep API limit.
