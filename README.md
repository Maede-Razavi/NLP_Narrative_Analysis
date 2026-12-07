# NLP Narrative Analysis

## Project Overview

This project presents a partial reproduction and extension of the paper *Are Large Language Models Capable of Generating Human-Level Narratives?* using Gemini 3.5 Flash-Lite.

The project investigates narrative comprehension and emotional trajectories at three levels:

- **Macro-level:** Story arc identification.
- **Meso-level:** Turning point identification (TP1–TP5).
- **Micro-level:** Arousal and valence analysis.

## Dataset

The original dataset consists of 1,638 narratives, including 819 human-written movie synopses and 819 corresponding GPT-4-generated synopses.

## Repository Structure

| Notebook | Description |
|---|---|
| `00_openai_model_availability.ipynb` | Investigation of available OpenAI models. |
| `01_data_preparation.ipynb` | Dataset preparation and preprocessing. |
| `02_narrative_comprehension.ipynb` | Story arc and turning point identification and evaluation. |
| `03_arousal_valence.ipynb` | Emotional trajectory analysis using arousal and valence. |

## Experimental Environment

- Python
- Google Colab
- Gemini API
- Gemini 3.5 Flash-Lite

## Reproduction Instructions

1. Clone or download this repository.
2. Open the notebooks in Google Colab.
3. Install the required dependencies as specified in the notebooks.
4. Obtain the required dataset and configure the corresponding file paths.
5. Configure your API credentials securely.
6. Run the relevant notebooks in numerical order.

## Data Requirements

The notebooks use the original dataset associated with the paper *Are Large Language Models Capable of Generating Human-Level Narratives?* and the NRC Valence, Arousal, and Dominance (NRC-VAD) Lexicon.

The following input files are required:

- `ground_truth_arc.json`
- `ground_truth_tp.json`
- `narratives.json`
- `NRC-VAD-Lexicon.txt`

Place these files in `NLP_Final_Project/data/original/` in Google Drive.

The notebooks use `/content/drive/MyDrive/NLP_Final_Project` as the project directory. Modify this path if necessary.

## Data Sources

The original datasets are not included in this repository. They can be obtained from the following official sources:

- Original paper: https://aclanthology.org/2024.emnlp-main.978/
- Original code and dataset: https://github.com/PlusLabNLP/Narrative-Discourse
- NRC-VAD Lexicon: https://saifmohammad.com/WebPages/nrc-vad.html

Please follow the licensing and usage conditions of the original data providers.

## Dependencies

- openai
- google-genai
- google-auth
- jedi
- numpy
- pandas
- scikit-learn
- matplotlib
- seaborn
- tqdm

## API Configuration

Configure the following credentials using Google Colab Secrets:

- `OPENAI_API_KEY` (for notebook 00)
- `GEMINI_API_KEY` (for the Gemini experiments)

Users must provide their own API credentials.


## Author

Maede Razavi

Natural Language Processing (CAI 5307)

University of South Florida — Fall 2026
