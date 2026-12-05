## Gemma 4 Developer Agent

This is a coding AI gent developed for the [Gemma 4 Developer Agent](https://www.kaggle.com/competitions/gemma-4-developer-agent) Kaggle
competition using [Google ADK](https://github.com/google/adk-python).
It uses [Gemma 4 31B W4A16](https://huggingface.co/google/gemma-4-31B-it-qat-w4a16-ct) model, six workspace tools, and a 10-minute task budget to do
the job.
The agent is derived from [this work](https://www.kaggle.com/code/verracodeguacas/gemma-4-agent-budget-fit-single-agent).

### Kaggle Results

The agent finished 121st out of 7,141 (in top 2%) on the private leaderboard.

| Public score | Private score |
|--------------|---------------|
| 0.20         | 0.18          |

### Run

Package the configuration from the repository root and use the
[Kaggle starter notebook](https://www.kaggle.com/code/ryanholbrook/getting-started-gemma-4-developer-agent)
to run it with the competition harness.
Our local evaluation used `swegemma==0.2.11` and `adk-submission==0.2.13`.

```bash
zip submission.zip agent.yaml eval_config.yaml configs/sampling.yaml prompts/system.md LICENSE
```

### License

Content of this repository is licensed under Apache 2.0 (see [LICENSE](LICENSE)).
