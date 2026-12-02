# Reproducing the DIPy-AI LPBF case study

Use the repository revision cited in the manuscript when available. Run the
commands below from the repository root with Python 3.13 or newer and uv.

```bash
uv sync --locked
```

The replay uses the tracked NIST AMS 100-69 input
`data/AMS_NIST/part01/L0001.csv` and the retrieval corpus
`data/RAG_data/NIST.AMS.100-69.pdf`. Keep the replay directory limited to the
cited CSV and the retrieval directory limited to the cited PDF. The workflow
uses the system prompts and anomaly thresholds in `src/dipy_ai/config.py`,
the routing descriptions in `src/dipy_ai/tools/tool_bundles.py`, and the
retrieval settings in `src/dipy_ai/tools/rag_tool.py`.

Validate the input and four question chains offline:

```bash
uv run --locked python scripts/generate_scenario_chats.py --dry-run --data-folder data/AMS_NIST/part01 --steps 10 --seed 42
```

For live generation, configure `GROQ_API_KEY` and
`GOOGLE_EMBEDDING_API_KEY` as described in the [root README](../README.md).
Both Groq models must be available to the account. Point `RAG_CHROMA_DB`
at a fresh directory for this experiment so the workflow builds the Chroma
index from the cited PDF using Google's `gemini-embedding-2` model.

```bash
export RAG_DATA_FOLDER=data/RAG_data
export RAG_CHROMA_DB=data/RAG_chroma/reproduction
uv run --locked python scripts/generate_scenario_chats.py --model openai/gpt-oss-20b --data-folder data/AMS_NIST/part01 --steps 10 --seed 42
uv run --locked python scripts/generate_scenario_chats.py --model openai/gpt-oss-120b --data-folder data/AMS_NIST/part01 --steps 10 --seed 42
```

Both commands read the four user questions per scenario from
`outputs/20b-model/{B,Z,R,P}.json` in order. Only the user messages are
loaded. Each scenario starts with empty conversation history and its own
seeded simulator. The replay freezes after record 10 and the model's answers
remain in context across the four turns. The modes are:

| ID | Replay mode |
| --- | --- |
| B | `clean` |
| Z | `laser_failure` |
| R | `laser_failure_sensor_and_melt_pool` |
| P | `position_noise` |

New transcripts are written to `outputs/reproduction-gpt-oss-20b/` and
`outputs/reproduction-gpt-oss-120b/`. Each scenario is saved once all four
answers are available. Each question allows up to five attempts, with a
60-second wait between failed attempts. Existing transcripts require
`--overwrite`. Use a separate `--output-dir` to retain each rerun.

For checking the paper's observations against the original answers, use
`outputs/20b-model/` for the manual 20B series, `outputs/20b-model-v2/` for
the scripted 20B series, and `outputs/120b-model/` for the scripted 120B
series. The manual series used a changing process state and different
positional offsets. The seed fixes replay perturbations. Hosted model
responses can vary, and the original JSON files contain dialogue only, so
they cannot establish which bundles were selected or which passages
were retrieved on each turn.
