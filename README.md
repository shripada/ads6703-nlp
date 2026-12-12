# ADS 6703 Natural Language Processing: notebooks and data

Prof. Shripada Hebbar · T A Pai Management Institute, Manipal

This repo is your course folder. Slides, pre-reads and practice problems are on the course website: https://shripada.github.io/ads6703-nlp/

## First time

Follow the [laptop setup guide](https://shripada.github.io/ads6703-nlp/setup.html). In short:

```
git clone https://github.com/shripada/ads6703-nlp.git ADS6703
cd ADS6703
uv venv --python 3.12
uv pip install -r requirements.txt
uv run jupyter lab
```

Open `W00-setup-check.ipynb` and run all cells. Every line should end in ✅.

## Every week

```
cd ADS6703
git pull
uv run jupyter lab
```

`git pull` brings in the new workshop's notebooks and, after class, its solutions.

## What's here

```
ADS6703/
├── requirements.txt       the course libraries
├── W00-setup-check.ipynb  checks your setup
├── data/                  the course datasets
├── w01/                   Workshop 1: Text is data
├── w02/                   Workshop 2: From words to search
├── w03/                   Workshop 3: Guess the next word
├── w04/                   Workshop 4: Good review or bad review?
├── w05/                   Workshop 5: Which item matches best?
├── w06/                   Workshop 6: Which words mean the same?
├── w07/                   Workshop 7: What should we recommend next?
├── w08/                   Workshop 8: Can a computer read a whole sentence?
├── w09/                   Workshop 9: Can a computer write?
├── lab-test/              Lab test: text pre-processing for analysis

├── project-starter/       the mini project starter app: copy it out to your team's own repo

└── …                      more folders appear as the term goes on
```

Fill in the notebooks where they are. Files that have been published here never change afterwards, so `git pull` will not clash with your work. Please don't rename or move them.
