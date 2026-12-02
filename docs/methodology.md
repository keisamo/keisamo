# Methodology

Keisamo produces on-chain risk intelligence for public blockchain addresses.
This document describes how a result is produced and where its limits are.

## Scope

The quick check takes a public address and returns a 0–100 risk score with an
exposure breakdown. No account is required. A full report adds category-level
exposure and a recommended next step.

## Risk score

The score is a weighted composite of direct and indirect exposure to high-risk
categories, normalised to 0–100. Higher means more exposure.

The score is **not**:

- a probability that an address is criminal;
- a legal or compliance determination;
- a statement about the intent of the address owner.

An address with no activity or no balance on a network has nothing to attribute.
Network-level metrics stay at zero and do not lower the verdict of other
addresses in the same wallet.

## Exposure breakdown

Exposure is split into three groups that always sum to 100%:

- clean and exchange flows;
- high-risk services;
- sanctions and fraud.

The split is derived from findings, not generated separately, so the numbers
are always internally consistent.

## Findings and hop distance

A hop is one transfer step between addresses. Direct counterparties are hop 1;
their counterparties are hop 2, and so on.

Exposure found further from the address is weighted lower because attribution
becomes less certain with distance. Each finding carries:

- a category;
- an exposure share;
- a hop distance.

Categories are sanctions, fraud, mixers, bridges, jurisdiction, darknet and
gambling.

## Confidence, coverage and depth

Confidence reflects how much of the traced graph could be attributed. Depth is
the maximum hop distance reached. Coverage is the number of addresses screened
in the trace.

These values describe the analysis, not the trustworthiness of the address owner.

## Data sources

Results are built from public sanctions lists and risk datasets, including:

- OFAC SDN
- EU Consolidated
- UN Security Council
- UK HMT
- public blockchain data
- commercial risk datasets

Lists and datasets change. A result reflects the data available at the time of
the check.

## Determinism

The same address and the same data version produce the same score. Scores are
not re-randomised between checks.

## Limitations

Attribution is probabilistic. Several patterns create apparent proximity without
real connection:

- bridges and mixers that aggregate many users into one contract;
- exchange hot wallets shared by thousands of unrelated users;
- unlabelled clusters that may be legitimate services.

A high score is a prompt for review, not proof of wrongdoing. Always combine the
result with your own policies and, where required, a source-of-funds review.

## Changes

This document is versioned in this repository. Material changes to scoring or
data sources are reflected on the website methodology page:

https://keisamo.com/methodology/

## Contact

- Data corrections: https://github.com/keisamo/keisamo/issues
- Security: https://github.com/keisamo/keisamo/security/advisories/new
- Telegram: https://t.me/keisamo
