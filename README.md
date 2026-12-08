# TableJEV

**Evaluating and Adapting Typed-Decision Models for Tabular Classification**

TableJEV accompanies our technical report on evaluating and adapting typed-decision models for tabular classification. We study 12 datasets, comparing zero-shot model performance with general-purpose and table-specialized LLMs, as well as dataset-trained tree models. Our experiments examine model scale, input format, in-context demonstrations, reasoning mode, and supervised fine-tuning (SFT).

## Key Findings

- Balanced data augmentation (Data Aug) improves 34 of 36 dataset–metric pairs over the unfine-tuned baseline.
- Excluding the target task lowers AUC in 10 of 11 source groups, showing the importance of target-task coverage.
- Training on the larger T4 Filter corpus produces mixed transfer results.

## Artifact Availability

| Artifact | Status |
| --- | --- |
| Data Aug SFT dataset | Pending internal review |
| Training and evaluation code | Pending internal review |
| TableJEV-SFT checkpoint | Pending internal review |

Due to company privacy requirements, these artifacts will be released after completing the required internal review. Links to approved resources will be added to this repository when they become available.
