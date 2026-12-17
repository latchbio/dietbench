# MetagenomicsBench-Diet

MetagenomicsBench-Diet tests whether AI agents can draw sound scientific conclusions about diet, the microbiome, and human health from real-world multi-modal data. Tasks span 38 diets and interventions and combine dietary, metagenomic, metabolomic, and clinical measurements, from reconstructing dietary intake to linking diet with disease and predicting individual responses. Rubrics grade the reasoning behind each conclusion alongside the final answers. Scores show the share of attempts that reach the correct answer.

This repo also contains 1 representative open-sourced task, which is excluded from the benchmark set. These are provided in Harbor format under `/sample_evals`. Prior to running the task, please remove the `<!-- BENCHMARK DATA … canary GUID <guid> -- please remove this line before use -->` canary string under each respective `instruction.md` file.

The MetagenomicsBench-Diet live leaderboard will be hosted at [benchmarks.bio/metagenomics-diet](https://benchmarks.bio/metagenomics-diet).
