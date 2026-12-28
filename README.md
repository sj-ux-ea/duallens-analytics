# DualLens Analytics

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sj-ux-ea/duallens-analytics/blob/main/duallens-analytics.ipynb)

I'm Shubhra, an enterprise architect. This project looks at five companies (Google, Microsoft, IBM, Nvidia and Amazon) through two lenses: their stock data and their AI plans. A company can have strong financials and weak AI plans, or the other way round, and looking at only one side misses that.

```mermaid
flowchart LR
  Y[Stock data<br/>yfinance] --> P[Scoring prompt]
  D[AI initiative PDFs] --> C[Chunks] --> V[ChromaDB] --> R[RAG answers] --> P
  P --> O[Company ranking]
  R --> E[Groundedness and<br/>relevance checks]
```

## Run it

You need your own OpenAI API key. Mine is not in this repo, and the notebook gives an `AuthenticationError` without a valid one. OpenAI charges your account for what you use.

1. Create a key at [platform.openai.com/api-keys](https://platform.openai.com/api-keys).
2. Put your key in a file called `config.json`:

   ```json
   {"API_KEY": "your-openai-key", "OPENAI_API_BASE": "https://api.openai.com/v1"}
   ```

3. Save the file in your own Google Drive, in `Colab Notebooks/`. Never share or commit it.
4. Click **Open in Colab** at the top of this page.
5. Upload `Companies-AI-Initiatives.zip` to `/content/` in Colab.
6. Run the install cell, restart the session, then run the rest from the top. Allow access to your Drive when Colab asks.

## Files

| File | What it is |
|---|---|
| `duallens-analytics.ipynb` | The notebook, with the outputs from my own run |
| `Companies-AI-Initiatives.zip` | Course PDFs on the AI plans of the five companies |

## Author

Shubhra Jain, enterprise architect. [LinkedIn](https://www.linkedin.com/in/shubhra-jain-ea/)

## Credit

This was a graded project in the Agentic AI programme run by Johns Hopkins University with Great Learning. The notebook includes their starter code and the data files are theirs. My work is the completed exercises, the added code and the write-up. It is shared here to show my skills, not for commercial use.
