# DIVERGENCE

An autonomous financial research agent that finds the next signal in banking, NBFC and financial-services companies — by computing where paired numbers that should move together have diverged persistently.

Finding the Next Signal · ATMOS 2026 (BITS Pilani, Hyderabad) · Track A — Banking, NBFCs & Financial Services. Participant: Mrityunjay Mishra (solo).

## The Problem

Most AI finance tools summarise headlines. The real discoveries in financial research live between the documents, in broken numerical relationships — for example, a bank's headline asset quality improving while the cushion underneath it quietly thins. Spotting that by hand means building quarterly panels, checking paired series and arguing against your own finding, which is slow and easy to get wrong.

## Why I Built It

I built DIVERGENCE for the ATMOS 2026 hackathon to automate that investigation: build a quarterly numeric panel from public sources, compute paired series that should move together, and investigate only where the pair diverges persistently — then stress-test the finding before writing it up.

## How It Works

DIVERGENCE runs a six-stage pipeline on one company at a time. It ingests public Screener.in pages live (standalone and consolidated quarterly results, plus the annual balance sheet) and fetches price history from Yahoo Finance as market context. It builds a panel of 12 post-merger quarters (Sep-2023 to Jun-2026; the Jun-2023 pre-merger quarter is excluded as a structural break) and derives metrics such as NII, interest burden, the GNPA-NNPA gap and implied provision coverage. Three paired-series detectors — asset-quality gap, growth gap and spread relief — scan for persistent divergence with one transparent score (persistence x |drift| / sigma). The winning divergence is written up from templates whose every number is read out of the panel, with a claim-level evidence trail, source classes and live links, and strength graded by a fixed rubric. Finally it produces the brief in a fixed 8-part format as a professional PDF (Jinja2 to WeasyPrint), with the computed table and chart. The sample discovery, from a run on 15 Oct 2026 on HDFC Bank (NSE: HDFCBANK): headline gross NPA fell from its 1.42% peak (Dec-2024) to 1.17% (Jun-2026), but the provision coverage implied by the bank's own GNPA/NNPA pair slid from 73.9% (Sep-2023) to 65.0% (Jun-2026) over 8 straight quarters, while net NPA, at 0.41%, was still higher than in every quarter of the first panel year. Evidence strength: MODERATE. A second, independent verification run on ICICI Bank is in the repository as a check on the method.

## Technologies Used

- Python, with pandas for the numeric panel
- Screener.in public pages (parsed live) and Yahoo Finance (yfinance / chart API) as data sources
- Jinja2 and WeasyPrint for the PDF report
- No LLM is needed to run the MVP: every figure is produced by deterministic pandas code

## Architecture

The repository is a small Python pipeline: `run.py` is the CLI entry point for the six stages, `divergence/` holds the pipeline code, `tools/` holds helpers, `examples/` holds example runs, and `corroboration/` holds claim-level evidence files (including `hdfc_bank_icici_verification.json` for the ICICI Bank check). Data flows one way: ingest, panel, scan, hypothesis, evidence, report. There is no server and no database; each run fetches public data, computes the panel and writes the PDF and evidence files to disk.

## How to Run It

```bash
pip install -r requirements.txt
python run.py
```

Clone the repository, install the requirements and run the pipeline; it fetches public data, computes the panel and writes the report. Every figure is produced by deterministic pandas code from the fetched panel, so running it again gives the same numbers.

## Limitations

- The MVP covers one company at a time and was run end-to-end on HDFC Bank, with ICICI Bank as a verification check.
- It uses only public quarterly data, so some counterarguments — for example, whether a secured, mortgage-heavy merged book rationally needs less coverage — cannot be fully separated with public data alone.
- The primary numeric trail for the sample finding is a single aggregator parse (Screener.in), corroborated by independent press coverage of the filings; that is why its evidence strength is graded MODERATE, not Strong.
- This is research, not investment advice.

## What I'd Improve Next

- Run the pipeline across a full Track A company universe instead of one company at a time.
- Add more paired-series detectors and more source classes for each claim.
- Add the LLM layer described in the design (the LLM cites computed numbers; it never computes them).
- Add automated re-runs when new quarterly results are published.

## Engineering Decisions

- **Compute first, read second over starting from headlines:** the pipeline builds a quarterly numeric panel and computes paired series before any narrative is written, so findings come from numbers rather than from what is already being said about a company.
- **Deterministic pandas code over LLM-generated numbers:** every figure in the MVP is produced by code from the fetched panel, so a run is reproducible — clone the repo, run it, and you get the same numbers.
- **Paired-series divergence over single-metric screening:** a single metric can improve while the relationship underneath breaks, so the detectors watch pairs that should move together and flag only persistent divergence.
- **A devil's-advocate pass and a falsification condition over publishing a finding directly:** every finding must survive its strongest counterargument and state what would prove it wrong, which is what makes the brief honest about its limits.
- **Public sources only over paid data:** Screener.in and Yahoo Finance are free and public, so anyone can reproduce the run with no subscriptions or credentials.
