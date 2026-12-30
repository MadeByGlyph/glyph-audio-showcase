# Glyph Audio credits

Glyph Audio supplies the Windows interface, local task queue, voice selection, track previews and Glyph Cinematic handoff. These upstream projects power the audio processing.

| Feature | Technology and contributors | Terms |
| --- | --- | --- |
| Generate a new spoken line | [Qwen team at Alibaba](https://github.com/QwenLM/Qwen3-TTS) · [Qwen3-TTS-12Hz-0.6B-Base](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-0.6B-Base) | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| Convert a recording | [MyShell.ai and OpenVoice contributors](https://github.com/myshell-ai/OpenVoice) · [OpenVoice V2 converter](https://huggingface.co/myshell-ai/OpenVoiceV2/tree/main/converter) | [MIT](https://github.com/myshell-ai/OpenVoice/blob/main/LICENSE) |
| Isolate vocals | [MDX-Net and the Ultimate Vocal Remover model community](https://github.com/TRvlvr/model_repo) | [Upstream model terms](https://github.com/TRvlvr/model_repo) |
| Separate four stems | [Meta and the Demucs contributors](https://github.com/facebookresearch/demucs) · [StemSplitio ONNX export](https://huggingface.co/StemSplitio/htdemucs-onnx) | [MIT](https://github.com/facebookresearch/demucs/blob/main/LICENSE) |
| Clean dialogue | [Xiph.Org and RNNoise contributors](https://github.com/xiph/rnnoise) · [FFmpeg filter model collection](https://github.com/richardpl/arnndn-models) | [BSD-style license](https://github.com/xiph/rnnoise/blob/main/COPYING) |
| Decode, mix and export | [FFmpeg](https://ffmpeg.org/) · [Gyan Windows builds](https://www.gyan.dev/ffmpeg/builds/) | [FFmpeg licensing](https://ffmpeg.org/legal.html) |

The local runtime uses [Python](https://www.python.org/), [PyTorch](https://pytorch.org/), [Transformers](https://github.com/huggingface/transformers), [ONNX Runtime](https://onnxruntime.ai/) and [NumPy](https://numpy.org/). Optional authorized link import uses [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [Node.js](https://nodejs.org/).

Glyph Audio associates two local speaker embeddings with each saved name. Qwen3-TTS uses one for new speech. OpenVoice V2 uses the other to change an existing recording. The screenshots use synthetic Windows speech and a generated test picture.

Use voice references with speaker permission. Check the rights for the underlying media and identify generated or converted voices when sharing the result.

## Voice directions

Glyph Audio matches English descriptions to delivery presets with [all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) from Sentence Transformers, based on [MiniLM from Microsoft Research](https://github.com/microsoft/unilm/tree/master/minilm). The [Apache 2.0 license](https://www.apache.org/licenses/LICENSE-2.0) covers the model and [Hugging Face Tokenizers](https://github.com/huggingface/tokenizers). ONNX Runtime performs local inference. Glyph Audio combines the result with explicit instructions such as softer or slower.

[Rubber Band](https://breakfastquay.com/rubberband/) by Chris Cannam and Particular Programs Ltd. adjusts pitch and tempo through [FFmpeg](https://ffmpeg.org/ffmpeg-filters.html#rubberband). FFmpeg also shapes brightness and dynamics. Glyph Audio changes the rendered voice before it reaches the mix. These controls approximate one vocal delivery at a time.
