# AI pipelines for text, images and audio

A Colab workbook explores text, audio and image inference through task-specific pipelines.

[Read the notebook](main.ipynb)

## Try it

Start with classification and inspect the returned fields before moving to audio and images. Restart the runtime between large models if memory runs low.

## Setup

Open [main.ipynb](https://colab.research.google.com/github/stevevendaga/ai-huggingface-pipeline-lab/blob/main/main.ipynb) in Colab with a GPU. Add `HF_TOKEN` to Colab Secrets and grant this notebook access. Install the packages below in a new first cell, then run the notebook in order.

```python
%pip install -q "python-dotenv" "torch" "transformers>=4.53,<5" "huggingface-hub" "diffusers" "accelerate" "datasets<4" "soundfile" "Pillow" "sentencepiece" "sacremoses" "protobuf"
```
