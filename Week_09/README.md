# Generative AI – Week 9

This folder contains the provided `attention_viz.py` script for visualizing and comparing attention in BERT and GPT-2.

## Install dependencies

```bash
python -m pip install -r requirements.txt
```

## Run

```bash
python attention_viz.py
```

Optional arguments:

```bash
python attention_viz.py --text "The cat sat on the mat because it was tired." --layer 5 --head 3
```

The script saves generated plots in an `outputs` folder.
