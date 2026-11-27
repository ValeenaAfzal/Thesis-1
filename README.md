# Thesis 1: Aligning disaster knowledge graphs with FLORA

## Version 1 in one paragraph

In Version 1, we tested FLORA on disaster records from ReliefWeb and EM-DAT. Its biggest problem was dates: FLORA counts two dates as matching only if they are exactly the same, but different sources often record the same disaster a few days apart (for example 21 July vs 24 July). We added C3, which scores dates by how close they are: 3 days apart scores high, more than a set limit (for example 30 days) scores zero, and identical dates score the same as before. We also make sure FLORA doesn't drop these date scores in later rounds. We changed nothing else, so plain FLORA and FLORA + C3 ran on exactly the same inputs. On the development data, F1 rose from 0.486 to 0.688 with settings fixed in advance, and to 0.778 with settings tuned on the development data. Both gains are statistically significant. The test data hasn't been scored yet.

## Files (on the version-one branch)

- [Plain_FLORA_Explanation.txt](https://github.com/ValeenaAfzal/Thesis-1/blob/version-one/Plain_FLORA_Explanation.txt): how the original FLORA method works, step by step, with simple examples.
- [Version_1_C3_Graded_Date_Experiments.txt](https://github.com/ValeenaAfzal/Thesis-1/blob/version-one/Version_1_C3_Graded_Date_Experiments.txt): Version 1 in full: inputs, the C3 date rule, where it changes FLORA, the experiments and the results.
