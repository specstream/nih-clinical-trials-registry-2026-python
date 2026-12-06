# NIH ClinicalTrials.gov Registry 2026 Python CLI

Zero dependency Python CLI and starter kit for querying the **nih-clinical-trials-registry-2026** zero PII open dataset (614,817 live records on [SpecStream](https://specstream.ai/data/clinical-trial)).

## Live registry and dataset links

- Live full registry hub (614,817 records): [https://specstream.ai/data/clinical-trial](https://specstream.ai/data/clinical-trial)
- Interactive browser lookup tool: [https://specstream.ai/tools/clinical-trials-lookup](https://specstream.ai/tools/clinical-trials-lookup)
- Hugging Face 5,000 row sample: [https://huggingface.co/datasets/SpecStreamAI/nih-clinical-trials-registry-2026](https://huggingface.co/datasets/SpecStreamAI/nih-clinical-trials-registry-2026)
- Kaggle 5,000 row dataset: [https://www.kaggle.com/datasets/specstream/nih-clinical-trials-registry-2026](https://www.kaggle.com/datasets/specstream/nih-clinical-trials-registry-2026)
- Live API and MCP server ($2 free credit, no card required): [https://specstream.ai/signup?src=gh-nih-clinical-trials-registry-2026](https://specstream.ai/signup?src=gh-nih-clinical-trials-registry-2026)

## Usage

```bash
python3 query.py --limit 10
python3 query.py --search "keyword" --limit 20
```

## Live web data via SpecStream MCP

```bash
npx -y @specstream/mcp-server
```

## License

MIT
