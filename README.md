# Voices-CWS Task Comparison: Interview vs. Reading

This project compares disfluency patterns and linguistic features in children who stutter (CWS) in two speech tasks, an interview about their stuttering experiences, and a reading passage. The analysis includes parsing of CHAT-format transcripts, extraction of linguistic features, and visualization of the differences across tasks.

## Research Question

Do children who stutter show different disfluency patterns and linguistic performances when they are in the interview setting compared to when they are reading aloud?

## Data

The Voices-CWS corpus from FluencyBank (TalkBank) includes video-recorded sessions of children who stutter which are transcribed in CHAT format. Each child completed both an interview task and a reading task. Interview task consists of six fixed questions about their stuttering experience and the reading task contains a short standardized passage.
**Note on data access**: The Voices-CWS transcripts are not included in this 
repository per FluencyBank consortium access rules. To reproduce this analysis, 
register at https://talkbank.org and request FluencyBank access, then download 
the Voices-CWS corpus and place the `interview/` and `reading/` folders inside 
a `data/` directory.

- **Source**: Bernstein-Ratner & MacWhinney (2018), Voices-CWS Corpus from FluencyBank, doi:10.21415/T5Q692

- **Original data**: 26 interview transcripts, 22 reading transcripts
- **Analysis sample**: 22 paired transcripts
- **Excluded**: 4 transcripts that have only interview files (08fb, 11m, 504, 505) without matching reading files
- **Population**: All participants are children who stutter; no control group is included in this corpus

## Method

### Parsing
To handle some files that have non-standard headers, `pylangacq` library and `strict=False` were used in the transcripts. The transcripts were parsed by `%mor`, the morphological tier. Disfluency markers are not included in the parsed tokens and were extracted from the raw transcript directly in each utterance's `tiers` dictionary.

### Speaker filtering
To identify children's speech, the transcripts were filtered to include only participant codes starting with `CHI` or `PAR` and the variants such as `PAR0` and `PAR1`. Adult speakers starting with `INV`, `INT`, and `FEM` were excluded.

### Features extracted (per transcript)
- Total utterances
- Total words (clitic placeholders, disfluency markers, and punctuation were excluded)
- Mean utterance length (words per utterance)
- Unique words and type-token ratio (TTR = number of unique words / total number of words)
- Filled pauses (`&-um`, `&-uh`, ...)
- Word repetitions (`[/]`)
- Word revisions (`[//]`)
- Non-speech vocalizations (`&=laughs`)
- Total disfluencies and disfluency rate per 100 words

## Files
```
voices-cws-task-comparison/
├── data/               # NOT INCLUDED — see Data section
│   ├── interview/      # 26 .cha transcripts
│   └── reading/        # 22 .cha transcripts
├── figures/            # 8 .PNG plots
├── results/
│   └── features.csv    # Extracted features
├── 01_voices_cws_explore.ipynb
└── README.md
```

## How to Run

1. Open `01_voices_cws_explore.ipynb` in Google Colab
2. Mount Google Drive when prompted
3. Place the project folder at `/content/drive/MyDrive/voices-cws-task-comparison/` so the data paths resolve
4. Runtime → Run all

The notebook installs `pylangacq` and writes outputs to `figures/` and `results/`.

## Results

### Disfluency rate differs strongly by task
Children showed about twice the disfluency rate in interview compared to reading (mean 10.5 per 100 words in interview while 5.4 in reading; see figure 1).
Individual patterns were mixed. 13 of 22 participants had lower disfluency rates in reading, while 9 had higher rates in reading. This individual variability is visible in figure 2.
A paired-samples t-test confirmed that the performance between tasks was significantly different within-participant (t(21) = 2.15, p = .044).

![Figure 1: Disfluency rate by task](figures/01_disfluency_rate_boxplot.png)
![Figure 2: Slope chart of disfluency rate change](figures/02_disfluency_rate_change_boxplot.png)

### Disfluency profile, not just rate, changes by task
Interview disfluencies were dominated by filled pauses (~90%) and the majority of reading disfluencies were word repetitions (~66%; figure 4). The two task contexts show different disfluency patterns within the same children.

![Figure 4: Disfluency type composition by task](figures/04_stacked_bar_disfluency_types.png)

### Disfluency rate is independent of transcript length
A linear regression of disfluency rate on transcript length yielded β = -0.002, R² = 0.003 (figure 3), which are almost zero. That means, transcript length does not predict disfluency rate.

![Figure 3: Disfluency rate vs. transcript length](figures/03_regression_words_vs_rate.png)

### TTR differs sharply by task
Reading transcripts had higher type-token ratios than interview transcripts (median 0.65 vs. 0.40; figure 6). This is probably because reading transcripts are short (about 150 words) so that the proportion of unique words can be high. However, interview transcripts are much longer (about 500 words) with the common words like "I" or "and" repeated many times, which lowers the ratio.

![Figure 6: TTR by task](figures/06_ttr_violin.png)

### Lexical diversity weakly predicts disfluency rate
Across all 44 transcripts pooled together, TTR appeared correlated with disfluency rate (figure 5), but this result likely reflects the strong task differences. When the two tasks were examined separately, TTR was positively associated with disfluency rate within interview transcripts (β = 45.3, R² = 0.14), while there was essentially no relationship within reading transcripts (β = −0.9, R² = 0.00).

![Figure 5: Disfluency rate vs. TTR](figures/05_regression_ttr_vs_disfluency.png)

### Individual variation is large
Per-participant ranking (figure 7) shows substantial differences in disfluency rate between children. Some participants showed minimal task differences while others showed dramatic shifts. Disfluency rate also varied with age (figure 8). See Limitations for caveats on interpreting age effects.

![Figure 7: Per-participant disfluency ranking](figures/07_ranked_per_participant.png)
![Figure 8: Disfluency rate by age and task](figures/08_disfluency_by_age_task_combined_ci.png)

## Limitations

- **No control group**: All participants are children who stutter; this analysis cannot make claims about how CWS differ from fluent speakers.
- **Small N**: 22 paired participants. To generalize the results, a larger size of sample would be required.
- **Mixed transcript provenance**: Some files are human-transcribed (`CHI` speaker code) while others are Batchalign-automated (`PAR`/`PAR0`/`PAR1`). Automated transcripts of speech may be less accurate than human-transcribed.
- **Multi-session participants**: Some of participants share a participant number, such as 10m and 10ma, or 16fa and 16fb, which may include multiple sessions of the same child. However, this could not be confirmed from the available metadata. Each transcript was treated as one observation in the analysis. If there are some participants repeatedly attended sessions, the number of effective participants would be smaller than 22. In addition, the within-person observations would not be statistically independent.

- **Cross-sectional age structure**: Age effects in figure 8 reflect comparisons between different children at different ages, not longitudinal data in children development.
- **Header inconsistency**: One interview file (13f.cha) contained a non-standard `@ID:` field; this was included by bypassing the validation, using `strict=False`, when data was loaded.

## References
Bernstein-Ratner, N., & MacWhinney, B. (2018). FluencyBank: A new resource for fluency research and practice. *Journal of Fluency Disorders*, 56, 69–80.

## Tools used

- Python 3, Google Colab
- `pylangacq` for CHAT parsing
- `pandas`, `numpy` for data manipulation
- `scikit-learn` for linear regression
- `matplotlib`, `seaborn` for visualization