# What you must still add to the GitHub repository (do not upload this file)

The pack in this folder fixes README, requirements.txt, model names, training defaults and one syntax error in advisor.py.
Replace the files in the repository with `README.md`, `requirements.txt`, `scripts/*.py` (put them in the repository root) and the `supplementary/` folder.

## You must provide (I do not have these files)
1. `requirements.txt` -> overwrite with `pip freeze > requirements.txt` run inside the experiment environment (A100).
2. `supplementary/S1_test_predictions.csv` (instance-level predictions of BiCAEF and lexical probes, 580 test claims).
3. `supplementary/S2_shortcut_analysis.py` (script behind Section 5.3).
4. `supplementary/S3_duplicate_check.py` (exact-duplicate removal + char-level TF-IDF test-train similarity; the paper reports 6 pairs >= 0.80, 1 pair >= 0.90, max 0.947).
5. The code that loads KazFakeCorpus-Real (real_ru.json, fake_ru.json) and the fixed 70/15/15 partition. The current generation scripts read `--stances`/`--bodies` files with columns Headline1, Body ID, articleBody (these names match the FNC-1 format), not the corpus described in Section 3.1.
6. The web-search filter that excludes the fact-checking domains and URL markers (Section 3.1.1). No such code exists in the repository; only the domain list is included here.
7. The AQIQAT prototype code (Section 5.5 says it is provided via the repository).
8. KazFakeCorpus-Real with the generated explanation streams and the partition, or a statement in the paper that it will be deposited (Zenodo) with a DOI.
9. A GitHub release (the Data Availability Statement says "release accompanying this article").

## Check before uploading
- Run `python advisor.py --help` and one short training run to be sure the fixed file works.
- The explanations in your data were produced by GPT-OSS-120B: confirm that no Qwen-generated column is mixed in.
