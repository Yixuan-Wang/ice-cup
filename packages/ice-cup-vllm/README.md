# `ice-cup-vllm`

Prepackaged [vLLM](https://github.com/vllm-project/vllm) environment recipes.

See the official [repo](https://github.com/vllm-project/vllm) and [release](https://github.com/vllm-project/vllm/releases) for more details on vLLM and [changelog](./CHANGELOG.md) for prepackaged environment updates.

## Overrides

Override files in [`overrides/`](./overrides/) can be passed to `uv pip install` via `--overrides` to adjust dependency constraints without modifying the lockfile.

### `transformers5` — allow Transformers 5.x

vLLM pins `transformers<5`. Use this override to lift that constraint and allow `transformers>=5.0,<6.0`:

```sh
uv pip install --python .venv-transformers5 -e . --overrides overrides/transformers5.requirements.txt
```
