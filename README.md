# How L1 Shapes Urdu Vowels
## A Phonetic Study of Multilingual Speakers in Pakistan

**Author:** Shizza Fatima Shafqat  
**Course:** DH 281 / DA 281 / GERM 303 - Analyzing Linguistic Data

---

## Abstract

After Pakistan's creation in 1947, Urdu was adopted as the national language—not because it was the majority's mother tongue, but as a neutral lingua franca to unify the diverse country. However, only 8.5% of Pakistanis speak Urdu natively. This study investigates acoustic variation in Urdu vowel production using formant analysis (F1 and F2) with PRAAT, focusing on speakers from five different L1 backgrounds: **Punjabi, Sindhi, Balochi, Shina, and Pashto**.

This work is guided by methodology from Mahvish Farooq's 2014 thesis, *"An Acoustic Phonetic Study of Six Accents of Urdu in Pakistan."*

## Research Question

**How do vowel formant patterns (F1 and F2) in Urdu differ among second-language speakers from Balochi, Pashto, Sindhi, Punjabi, and Shina language backgrounds?**

## Key Findings

| Vowel | Observation |
|-------|-------------|
| /ɪ/ (high front) | Wide variation in F2; Shina and Punjabi speakers produce fronted variants while Sindhi and Balochi show more centralized realizations |
| /ə/ (mid-back) | Low F2, but Pashto and Balochi show higher F1 |
| /ɑː/ (low back, long) | Acoustically stable across all groups |
| /ʊ/ (high back, short) | More F2 variation; Pashto and Shina speakers produce slightly fronted forms |

### Conclusions

- L1 phonological systems systematically influence Urdu vowel realizations, especially in terms of frontness and centralization
- Vowels like /ɪ/ and /ə/—present in most L1 inventories—remain stable, while others such as /ɑː/, /oː/ and /ɔː/ show signs of L1-driven variation or substitution
- Multilingualism in Pakistan affects the acoustic shape of Urdu vowels, revealing how linguistic backgrounds influence articulation

## Methodology

1. **Word List Design**: A scripted set of Urdu words containing a variety of vowel sounds
2. **Participant Recruitment**: Via WhatsApp and Instagram using informal snowball sampling
3. **Recording**: Participants submitted recordings by reading a word list; most speakers were based in Islamabad
4. **Audio Processing**: WhatsApp audio files (.opus) were converted to .wav format for PRAAT compatibility
5. **Analysis**: Speech was segmented manually using PRAAT; vowels were labeled with IPA symbols
6. **Data Export**: Formant values (F1, F2, F3, F4) were extracted as .txt files and imported into RStudio for visualization

## Project Structure

```
DH281_final_project/
├── final_project.Rmd       # Main R Markdown analysis script
├── balochi/                 # Formant data for Balochi L1 speakers (42 files)
├── pashto/                  # Formant data for Pashto L1 speakers (43 files)
├── punjabi/                 # Formant data for Punjabi L1 speakers (33 files)
├── shina/                   # Formant data for Shina L1 speakers (42 files)
├── sindhi/                  # Formant data for Sindhi L1 speakers (43 files)
├── urdu/                    # Formant data for Urdu speakers (44 files)
├── recordings_dh281/        # Original audio recordings
├── wav_recordings/          # WAV format audio files
└── *.pdf                    # Background research documents
```

## Data Format

Each `.txt` file contains formant measurements:
- `Time_s` - Time in seconds
- `F1_Hz` - First formant (vowel height)
- `F2_Hz` - Second formant (vowel frontness/backness)
- `F3_Hz` - Third formant
- `F4_Hz` - Fourth formant

File naming convention: `[vowel]_[word]_[language].txt`

## Requirements

### R Packages
```r
install.packages(c("tidyverse", "readr", "ggplot2", "ggrepel", "stringr"))
```

### Software
- [R](https://www.r-project.org/) (v4.0+)
- [RStudio](https://posit.co/download/rstudio-desktop/)
- [Praat](https://www.fon.hum.uva.nl/praat/)

## References

- Farooq, M. (2014). *An Acoustic Phonetic Study of Six Accents of Urdu in Pakistan.* PhD Thesis, University of Management and Technology.
- Grimes, C., Nida, E., & Fearing, F. (1963). Spectrographic measurements of male and female voices. University of Stockholm.
- Others cited in background documents

## License

This project is for academic purposes - DH281 Final Project.
