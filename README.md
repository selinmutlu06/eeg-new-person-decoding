# Borrowing other people's EEG to decode a new person

Selin Mutlu, Duke University

**Project page:** https://selinmutlu06.github.io/eeg-new-person-decoding/

This project asks how many minutes of EEG a decoder needs from a new person before it can tell which picture they are looking at, and how much of that recording other people's data can stand in for. It uses the 20 people in [Alljoined-1.6M](https://arxiv.org/abs/2508.18571), who each watched 16,540 everyday-object photos from [THINGS](https://pmc.ncbi.nlm.nih.gov/articles/PMC6793944) on a 32-channel consumer headset. A ridge decoder maps half a second of EEG onto each picture's CLIP embedding, and it is scored by how often the right picture is among its top five guesses out of 200 test pictures (chance is 2.5%).

With no data at all from the new person, a decoder trained on the other 19 people reached 12.4% top-5 accuracy. A decoder trained only on the new person needed about 21 minutes of their recording to do as well, and their full training set (about 3.7 hours) reached 18.6%. Mapping the other people's EEG onto the new person's with a small, regularized linear map helped more as the new person's data grew, from +0.2 points at 1 minute to +4.5 points at 120 minutes (bootstrap 95% CI 3.0 to 5.9, better for 18 of 20 people). At two hours the aligned decoder reached 18.0%, within about a point of the full set. Each person's ridge setting was chosen from what worked best for the other 19 people, so no person's own test pictures chose their setting. Across the ways of choosing it, the exchange rate moved between 21 and 29 minutes, so it is best read as roughly 20 to 30 minutes.

| New person's data | Own data | Plus other 19 | Plus other 19, aligned |
|---|---|---|---|
| 0 min | | 12.4 | |
| 1 min | 4.3 | 12.4 | 12.6 |
| 5 min | 7.7 | 12.4 | 13.2 |
| 15 min | 11.4 | 12.9 | 13.7 |
| 30 min | 13.4 | 13.1 | 14.9 |
| 60 min | 16.0 | 12.9 | 16.2 |
| 120 min | 17.3 | 13.5 | 18.0 |
| Full set (about 220 min) | 18.6 | | |

Top-5 accuracy (%), mean of 20 people, 3 random sets of pictures per budget. Details, figures and limitations are on the project page.

## Repository

```
index.html                                     project page (served by GitHub Pages)
notebooks/alljoined_20_people.ipynb            downloads all 20 people, 0, 1, 5 and 15 minute budgets with a fixed ridge setting
notebooks/alljoined_20_people_longer.ipynb     30, 60 and 120 minute budgets with a fixed ridge setting, and checks on persons 10, 16 and 19
notebooks/alljoined_20_people_fair_alpha.ipynb ridge setting chosen by cross-validation inside each budget (the earlier attempt described in section 3.5)
notebooks/alljoined_20_people_lopo_alpha.ipynb ridge setting chosen from the other 19 people; every number on the page
```

## Reproduce

The notebooks run in Google Colab on a normal CPU runtime and read the averaged EEG files (`avg-XX.npz`) and CLIP embeddings (`clip.npz`) from `MyDrive/alljoined`. `alljoined_20_people.ipynb` downloads and preprocesses the 20 people, and `clip.npz` comes from the CLIP cells in [alljoined-new-person-decoding](https://github.com/selinmutlu06/alljoined-new-person-decoding), the earlier 5-person version of this project. Run `alljoined_20_people.ipynb` first, then the longer, fair-alpha and leave-one-person-out notebooks in that order. Each notebook saves its progress after every person, so it can be rerun from the top after a disconnect.

Data from Alljoined-1.6M (CC BY-NC-ND 4.0), loaded through [EEGDash](https://github.com/sccn/EEGDash). The EEG and pictures are not redistributed here.
