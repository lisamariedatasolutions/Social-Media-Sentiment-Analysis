# Social Media Sentiment & Analysis
# Gypsy Rose Blanchard: Comparing Her Public Accounts

## Project Overview

This project examines Gypsy Rose Blanchard’s public accounts across documentaries, podcasts, her memoir, released prison calls, and trial testimony.

Python supports transcript collection, text processing, topic searches, passage comparison, and sentiment analysis. Manual review connects selected passages to video clips, researcher notes, and unresolved questions.

## Research Topics

- BB-gun awareness
- Knowledge of reported illnesses
- Awareness of prison calls becoming public
- Motive and planning

## Libraries and Modules

### Third-Party Libraries

| Installation name | Import used | Purpose |
|---|---|---|
| `pandas` | `import pandas as pd` | Create, combine, filter, and export research tables |
| `scikit-learn` | `TfidfVectorizer` | Convert passage wording into numerical features |
| `scikit-learn` | `cosine_similarity` | Calculate similarity between passages |
| `vaderSentiment` | `SentimentIntensityAnalyzer` | Calculate exploratory sentiment scores |
| `google-api-python-client` | `from googleapiclient.discovery import build` | Connect to the YouTube Data API and retrieve playlist metadata |
| `youtube-transcript-api` | `YouTubeTranscriptApi` | Retrieve available video captions |
| `youtube-transcript-api` | `RequestBlocked`, `IpBlocked` | Handle blocked caption requests |
| `IPython` | `display` | Display DataFrames in the notebook |
| `matplotlib` | `import matplotlib.pyplot as plt` | Imported for plotting; no plot is generated in the reviewed notebook |
| `wordcloud` | `WordCloud` | Imported for word-cloud exploration; no word cloud is generated in the reviewed notebook |

### Python Standard Library

These modules are included with Python and do not require separate installation.

| Module | Import used | Purpose |
|---|---|---|
| `pathlib` | `from pathlib import Path` | Manage file and folder paths |
| `json` | `import json` | Read and save caption JSON files |
| `re` | `import re` | Parse timestamps and search text patterns |
| `getpass` | `from getpass import getpass` | Request the API key through a hidden input prompt |
| `time` | `import time` | Space out caption requests |
| `itertools` | `from itertools import combinations` | Generate unique passage pairs |

### Optional Spelling Review

| Installation name | Import used | Purpose |
|---|---|---|
| `pyspellchecker` | `from spellchecker import SpellChecker` | Flag possible spelling errors in researcher-written notes |

Spelling suggestions are reviewed manually. Transcript quotations, names, filenames, and passage IDs are preserved.

## Installation

Run this in a Python code cell:

```python
%pip install pandas scikit-learn vaderSentiment google-api-python-client youtube-transcript-api ipython matplotlib wordcloud
```

For the optional spelling-review cell:

```python
%pip install pyspellchecker
```

## Data Sources

- Saved Markdown transcripts
- YouTube playlist metadata
- Saved YouTube caption JSON files
- Selected memoir passages
- Researcher-selected video excerpts

## Workflow

1. Load local Markdown transcripts.
2. Create a source table and timestamped transcript segments.
3. Load saved playlist metadata and captions.
4. Combine Markdown and YouTube segments.
5. Define topic keywords.
6. Retrieve matching passages with surrounding context.
7. Optionally compare wording across sources.
8. Calculate exploratory sentiment scores.
9. Review and select relevant passages manually.
10. Build the timeline, comparison matrix, and episode essentials.
11. Export selected tables to CSV.

## Main DataFrames

| DataFrame | Contents |
|---|---|
| `transcripts` | Markdown filenames and full text |
| `sources_df` | Combined source information |
| `playlist_df` | YouTube playlist metadata |
| `videos_df` | Deduplicated videos prepared for caption collection |
| `collection_status_df` | Caption collection results |
| `youtube_sources_df` | Source information for saved YouTube captions |
| `youtube_segments_df` | Timestamped YouTube caption segments |
| `segments_df` | Combined Markdown and YouTube transcript segments |
| `passages_df` | Automatically retrieved passage-topic matches and context |
| `comparisons_df` | Cross-source passage pairs and cosine similarity scores |
| `sentiment_df` | Transcript segments with VADER sentiment scores |
| `topic_review` | Passages filtered to the selected topic |
| `focused_review` | Topic passages filtered by additional search terms |
| `selected_passages_df` | Manually selected evidence, clip references, and notes |
| `timeline_df` | Events and source-publication milestones |
| `matrix_df` | Compared accounts and researcher assessments |
| `episode_essentials_df` | Proposed episode structure and essential material |

## Using the Notebook

Update the local paths in the setup cell before running the notebook.

Saved transcripts, playlist metadata, and captions support analysis without collecting the same data again. The API and caption-download cells are optional when those files are already available.

The YouTube Data API retrieves playlist metadata. Caption retrieval uses `youtube-transcript-api` separately. An API key is entered through the hidden prompt rather than written into the notebook.

The cross-source comparison cell can generate millions of pairs and require substantial time and memory. It is optional when reviewing the final manually selected research tables.

## Analysis and Interpretation

- Keyword matches identify passages for review.
- Surrounding context supports interpretation of short transcript segments.
- TF-IDF and cosine similarity measure shared wording.
- VADER scores describe the emotional tone of wording.
- Manual review assesses differences between accounts.

Similarity and sentiment scores do not establish contradiction, truthfulness, credibility, intent, or diagnosis.

## Final Research Package

- Selected passages and video-clip references
- Researcher summaries
- Comparison matrix
- Timeline
- Responses and unresolved questions
- Episode essentials
- CSV exports

## Source Handling

Original statements are distinguished from interviewer commentary and researcher interpretation. Original event and recording dates are separated from publication and repost dates where available.

Automated captions may contain transcription errors. Third-party compilations are identified separately from their underlying sources.

## Author

Lisa Nutter
