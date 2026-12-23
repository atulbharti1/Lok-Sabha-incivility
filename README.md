# Incivility in the Lok Sabha, 2013 vs 2018

Code and results for the research note "Has Parliamentary Debate in India Become Less Civil?"
(Natural Language Processing, E1282, Hertie School, December 2026).

- `pipeline.ipynb`: Google Colab notebook that downloads the transcripts, builds speeches and passages,
  scores them with a zero-shot DeBERTa model and two baselines, validates against 100 hand-labelled
  passages, and produces the tables and figures.
- Results: CSV tables and figures used in the note.

Data: Lok Sabha debates (English versions) from RaviRasputin/Parliamentary_Debates-Lok-Sabha-,
downloaded by the notebook.
