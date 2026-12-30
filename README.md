# Srikanth Samy

I study applied math at UC Berkeley. I like experiments where the choice of metric changes the answer. My latest work looks at how quickly a smaller transformer can catch a larger one and which parts of a conversation a coding agent should remember.

## Two experiments you can check on a laptop

| Research question | What I found | Reproduce the analysis |
|:---|:---|:---|
| [Can a smaller transformer reach the same loss sooner?](https://github.com/SrikanthSamy1/transformer-pretraining) | An 81M model matched a tuned 124M model’s validation loss in **30.6% less time** on an H100, using 29.4% more training tokens. | [27 runs](https://github.com/SrikanthSamy1/transformer-pretraining/blob/main/curves.csv) · [Python](https://github.com/SrikanthSamy1/transformer-pretraining/blob/main/analyze.py) |
| [Which tokens should a coding agent keep?](https://github.com/SrikanthSamy1/qwen-agent-memory) | Saving earlier assistant messages raised high-confidence command prediction from **49.8% to 59.3%** in a replay study. Average token loss got worse. | [24 windows](https://github.com/SrikanthSamy1/qwen-agent-memory/blob/main/window_scores.csv) · [Python](https://github.com/SrikanthSamy1/qwen-agent-memory/blob/main/analyze.py) |

Both repositories include the measurements, analysis code and tests. You can recompute the comparisons with the Python standard library.

## Project timeline

These dates mark experiments and project updates, including work that I published later.

- **Dec 23–25, 2026** · [Qwen3-8B](https://github.com/SrikanthSamy1/qwen-agent-memory#how-the-experiment-evolved) · I tested which tokens to keep, then checked how much the answer changed when each software issue counted equally.
- **Dec 19, 2026** · [Transformer pretraining](https://github.com/SrikanthSamy1/transformer-pretraining) · I tuned a baseline, held the token count fixed, then varied the number of layers across three paired seeds.
- **Dec 7, 2026** · [mini-vllm](https://github.com/SrikanthSamy1/mini-vllm) · I built a PyTorch inference engine and measured how continuous batching affects time to first token on Apple silicon.
- **Dec 7, 2026** · [Order book replay](https://github.com/SrikanthSamy1/l3-orderbook-mm) · I compared two C++ order book implementations on one million synthetic market messages and checked the result against a reference.
- **Aug 7, 2026** · [TokenOS](https://github.com/SrikanthSamy1/TokenOS) · Our team built a system for managing an agent’s context under a token budget. We placed second at the Snowflake, Beta Fund and EverMind hackathon.
- **Jul 23, 2026** · [Forecasting forgetting in CLIP](https://github.com/SrikanthSamy1/research-projects/tree/main/clip_forgetting_forecasting) · We used the first five epochs of fine-tuning to predict accuracy loss on previous tasks, holding out one dataset at a time.
- **Mar 3, 2025** · [Paleoclimate reconstruction](https://github.com/SrikanthSamy1/ACSEFDeepSeaGP) · An earlier project on using Gaussian processes to reconstruct ocean temperature and ice volume from sparse observations.
