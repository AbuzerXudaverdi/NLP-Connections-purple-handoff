# Purple Category Handoff

This folder contains the files needed to generate and score purple category groups for the NLP Connections project.

## Setup

```bash
python -m venv venv
venv/bin/python -m pip install -r requirements_purple.txt
venv/bin/python -c "import nltk; nltk.download(wordnet)"
```

## Generate Raw Purple Groups

```bash
venv/bin/python generate_candidate_groups_csvpy.py
```

This creates `candidate_groups.csv`.

## Score Purple Groups

```bash
venv/bin/python score_purple_candidates.py
```

This creates `candidate_groups_scored.csv`.

## Final Output

Use `candidate_groups_scored.csv`. Recommended rule:

- Use rows where `predicted_label` is `keep`.
- Treat `borderline` as backup/review only.
- Ignore `reject`.

## Mechanisms

- `compound_prefix`: answer goes before each displayed word.
- `compound_suffix`: answer goes after each displayed word.
- `anagram`: displayed words are anagrams.
- `verb_noun_association`: displayed nouns clue the hidden verb.

## Notes

The classifier was trained only for purple groups. Do not use `purple_group_classifier.joblib` for yellow, green, or blue groups.

The `optional_training/` folder contains the files used to sample groups, label them with Claude, prepare training data, and retrain the classifier. These are not required for normal generation/scoring.
