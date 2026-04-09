# I've Heard This Before
> As it turns out, you actually have not heard this before...

This repo hosts a python notebook that trains a small transformer language model on the lyrics of **your own Spotify liked songs**.
It was meant as a learning project, so I can better understand transformers, but it turns out the model's generations are very fun to read.

## What the notebook does

1. Collects the titles and artists of your Spotify liked songs via the Spotify Web API.
2. Fetches lyrics for each song through the Genius API.
3. Cleans the dataset (removes duplicates, non-lyrics results, foreign-language tracks, stray characters, etc.).
4. Trains a transformer from scratch on the resulting corpus.
5. Generates new lyrics with the trained model.

## Requirements

- Python 3.11
- A Spotify account (with liked songs)
- A Genius account (for lyrics access, it is free)

API keys for both services are needed, the notebook walks you through creating them step by step.

## Getting started

```bash
python3.11 -m venv .venv
source .venv/bin/activate
```

Then open [main.ipynb](main.ipynb) using something like vscode and select the venv as your kernel. All dependencies are installed from within the notebook itself, so you can just run the cells top-to-bottom.

Feel free to tweak the data collection, architecture, tokenization, or data-cleaning to improve output quality.

## Notes

I will not be making the data I collected and the models I trained public, as I am pretty sure it will get me in trouble.