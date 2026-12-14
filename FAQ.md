# Frequently Asked Questions

## What is a ghost bus?

A bus that counts down on the TFI Live app or on-street real-time sign — five
minutes, three, "due" — and then vanishes without arriving. In the NTA's audit
vocabulary this is a **No Show**; a bus that arrives without ever appearing on
real-time information is a **Ghost**. See [[Glossary]].

## Is this just one person's grudge about one route?

It started with Route 14 in Ballinteer — children getting to school, commuters
getting to work — but the FOI data covers the whole network: runtime creep on
every high-frequency route, 6,656 ghost-bus complaints across TFI services,
Route 74 failing punctuality in 19 of 19 periods, and a TD survey of 852
Dublin Rathdown residents where 29% reported ghost buses. See
[[Key-Findings]].

## The official reports say performance is around 4%. Why do you say 6.49%?

Both numbers come from the same NTA workbook. 6.49% is **actual** cancelled
kilometres — what passengers experienced. 4.32% is **deductible** lost km,
after 33.5% of cancellations were excused as "non-deductible" under contract
exceptions. The contractual standard is 2.0%, which Route 14 missed on either
measure in nearly every period. Recompute it: [[Data-Guide]].

## Didn't the NTA say "ghost bus" isn't a real term?

Yes — FOI 2026-0042 was refused in February 2026 on exactly that basis.
Meanwhile the TFI Contact Centre was logging complaints under "Ghost Bus/No
show bus" (6,656 cases) and Tracsis audits used `Ghost` and `No Show` as
official categories. The internal review upheld the refusal; a separate FOI
(2026-0076) released the records anyway. See [[FOI-Requests]].

## Why does the app show a bus that isn't coming?

Per the records: if no vehicle is tracking (AVL failure, cancelled trip),
TFI Live can fall back to the *scheduled* time, displaying a countdown for a
bus that does not exist. FOI 2026-0076 sought the change requests to remove
scheduled-time defaults; the campaign asks the NTA to publish the
implementation date. Dublin Bus's AVL server sends predictions to RTPI via
API, and the NTA says displays show that data verbatim — so a cancelled trip
that is not removed upstream becomes a ghost bus downstream.

## Are the figures reliable? Who checked them?

The figures are campaign computations from the NTA's own FOI-released
workbooks, which are in the repository precisely so anyone can recompute them
([[Data-Guide]]). AI agents were used to collate and cross-reference the
material; what they did and what humans verified is documented in
[[AI-and-This-Archive]]. Treat any number as a finding to verify before
citing — that is the archive's stated purpose.

## What does the campaign want?

From the dossier and draft letters in `00_Master_Dossier_and_Drafts/`:

1. Publish **actual** lost km alongside deductible lost km, so public reports
   match passenger experience.
2. Publish the date scheduled-time defaults will be removed from TFI Live
   when no vehicle is tracking — no countdown for a bus that isn't coming.
3. Explain the zero assessment of runtime creep's effect on passengers, and
   the assumption that passengers arrive randomly at stops.
4. A reliable Route 14 (and wider network) service that meets its own
   contractual standards — 2.0% lost km, 1.40 min EWT.
5. Honest FOI handling: no eightfold spikes in s.30(1)(a) withholding, no
   bank-draft-only payment barriers.

## How can I help or add my experience?

- Log every ghost bus with the TFI Contact Centre — those case categories
  became the 6,656 figure that contradicted the refusal.
- Tell your TDs; representations from Dublin Rathdown TDs feature throughout
  the correspondence archive and produced disclosures the FOI process
  withheld.
- Journalists/researchers: clone the repo, check the numbers, and cite with
  the FOI reference. Corrections: GitHub issue or brian.g.ward@gmail.com.

## Can I reuse this material?

Yes. Documents and data are CC BY 4.0 unless a file states otherwise;
FOI-released records remain their creators' copyright, with reuse of
public-sector information encouraged with attribution. Cite: *Brian Ward,
Dublin Ghost Buses — NTA / Dublin Bus Route 14 FOI Archive,
github.com/sumoward/dublin-ghost-buses*, plus the FOI reference for the
specific record.

## What is still missing?

The 51-record FOI 2026-0076 bundle (decision letter and schedule are in the
repo; the records themselves are a TODO before access expires 17 April 2027),
the Q2 2024 RTPI audit in usable form, Q4 2025 EWT, and the NTA's P1 2026
lost-km figures. See [[Timeline]] and [[FOI-Requests]].

## Who is Brian Ward?

A Dublin commuter and FOI campaigner who filed the requests, compiled the
evidence packs in December 2026 and published this archive. More at
https://sumoward.github.io/ — contact brian.g.ward@gmail.com.
