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

## Author

Maede Razavi

Natural Language Processing (CAI 5307)

University of South Florida — Fall 2026
