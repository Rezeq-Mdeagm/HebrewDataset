# Hebrew, Arabic and English Offensive Language Datasets

Labelled texts for training offensive language detection, including 5,217 texts in Hebrew.

![Number of texts per language and label](docs/images/labels.png)

| Language | Texts | Not offensive (0) | Offensive or hateful (1) |
| --- | --- | --- | --- |
| Arabic | 9,196 | 6,639 | 2,557 |
| English | 13,240 | 8,840 | 4,400 |
| Hebrew | 5,217 | 3,151 | 2,066 |

In Arabic, label 1 means hate speech. In English, it means offensive language.

**Warning:** the files contain offensive and hateful language.

## Files

Each folder under `Datasets` has the original data, a cleaned version, and an 80/20 split in `train & test`. Arabic and Hebrew are Excel files, and English is CSV.

The text is in the `text` column and the class in `label`. The original Arabic and English files use their own column names.

## Load it

    import pandas as pd
    df = pd.read_excel("Datasets/Hebrew/HebrewDataCleaned.xlsx")

The experiments that use this data are in [Offensive-language-detection-in-multilingual-environment](https://github.com/Rezeq-Mdeagm/Offensive-language-detection-in-multilingual-environment).
