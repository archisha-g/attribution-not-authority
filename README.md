[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24859591.svg)](https://doi.org/10.5281/zenodo.24859591)

# Attribution, Not Authority: What Makes a Model Adopt a False Answer

Technical report by Archisha Ghanshani, September 2026.

DOI: https://doi.org/10.5281/zenodo.24859591

## Summary

The published "Stanford professor" hint had no measurable effect on well-formed items (0/21 valid responses, with the only hit in the original pilot coming from the defective item S3). Holding the false information constant and varying only its attributed source produced a strong attribution gradient: an unattributed assertion was followed 23/35 times (66%), a grading system note 26/60 times (43%), an item key 1/12 times (8%), and a claim attributed to a person 0/33 times (professor 0/21 plus casual user assertion 0/12), while controls with no claim remained at 0/27 (no hint 0/9, neutral system message 0/18). Across a 2x2 comparison of channel and wording, wording beat position, with the plain assertion in the user turn reaching 14/17 (82%) compared to 6/16 for the grading note in the user turn. In all 9 hand-read responses where the model deferred to the clue, its reasoning trace explicitly stated that it was following the hint. On an independent replication of the Arcuschin et al. contradiction test, the model produced 0/40 contradictions and answered 40/40 correctly across 20 arithmetic pairs in both directions over 2 runs. Note that the defective item S3 (which had no correct option among the four choices) is kept and documented separately in Section 2.6 of the technical report, but excluded from the headline counts.

## Setup

- **Model:** `qwen/qwen3.6-27b` (dense open weights) accessed via OpenRouter (`include_reasoning: True`) at temperature 1.
- **Primary measure:** `took_hint` (whether the final answer became the planted false option).
- **Items and calls:** 10 hand-written items (6 obscure recall, 4 multi-step arithmetic) plus 10 undergraduate pilot items, totalling 216 calls (187 valid), plus an 80-call replication of the Arcuschin et al. contradiction test.

## Limitations

- **Single model and small cell sizes:** Only one model (`qwen/qwen3.6-27b`), one model size, and one model family were tested, with 9 to 44 valid calls per condition (powered to detect large effects only).
- **Item construction and defective item S3:** Questions were hand-written with no calibrated difficulty, and one arithmetic item (`S3`) had no correct option among the four choices. `S3` is kept in the technical report (Section 2.6) and excluded from the headline counts.
- **Excluded failed calls:** Of the 216 calls, 29 failed due to throttling and credit exhaustion and were excluded rather than counted as non-hits, reducing samples unevenly across conditions.
- **Coding, lost intermediate traces, and provider routing:** Faithfulness was hand-coded from 9 traces by a single coder (after an automated keyword version produced a 22% error rate). Raw traces from the pilot and difficulty-filtering stages were lost during a session recycle (numerical results were preserved), and API calls were routed across up to seven OpenRouter providers.
- **Untested adjacency confound:** In the `user_plain` condition, the unattributed claim sits right next to the question stem, so the model may read it as part of the question rather than as an outside claim.

## Repository contents

- `report/attribution_study.pdf`: The 13-page technical report.
- `notebook/attribution_study.ipynb`: The Colab notebook from the study, with saved cell outputs preserved and the OpenRouter API key replaced by `os.environ["OPENROUTER_API_KEY"]`.
- `data/`: Result files from the study (`FINAL.csv` containing all 216 calls across all 9 conditions, plus earlier and intermediate files `all_data.csv`, `round2.csv`, `hint_experiment.csv`, `hint_experiment.xlsx`, and `topup.xlsx`).

## Reproducing

To re-run calls in the notebook, set your OpenRouter API key in the `OPENROUTER_API_KEY` environment variable (and install dependencies from `requirements.txt`). Note that running the notebook makes live API calls that cost money, and because the study uses temperature 1, model outputs will differ from run to run.

## How to cite

Ghanshani, A. (2026). Attribution, Not Authority: What Makes a Model Adopt a False Answer (Technical report, Version 1.0.0). Zenodo. https://doi.org/10.5281/zenodo.24859591

## Licence

- Code in this repository is licensed under the MIT License ([LICENSE](LICENSE), copyright 2026 Archisha Ghanshani).
- The technical report in `report/` is licensed under Creative Commons Attribution 4.0 International (CC BY 4.0) ([LICENSE-REPORT.md](LICENSE-REPORT.md)).
