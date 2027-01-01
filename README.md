# vjepa-28.8m-q4

A small V-JEPA image classifier: 28.8 million weights in a 15.5 MB file. It sorts pictures into the 1,000 ImageNet-1K classes. **[Try it in your browser](https://kishordgupta.github.io/vjepa-28.8m-q4/)**: the model runs on your own device and your pictures are not uploaded.

**Mother model:** Meta's V-JEPA 2.1 ViT-B, from the Hugging Face copy [davevanveen/vjepa2.1-vitb-fpc64-384](https://huggingface.co/davevanveen/vjepa2.1-vitb-fpc64-384). Meta's original is at [facebookresearch/vjepa2](https://github.com/facebookresearch/vjepa2).

## Benchmark results

| Benchmark | Result |
|---|---|
| ImageNet-1K top-1 accuracy | **81.15%** (±0.34) |
| ImageNet-1K top-5 accuracy | **95.90%** |

Measured with `model.safetensors` on all 50,000 official validation images, one 256 × 256 center crop per image. The range is 95% and covers the choice of images.

## Performance

| | |
|---|---|
| Weights | 28.8 million |
| File size | 15.5 MB |
| Bits per weight | 4 on average |
| Input | 256 × 256 pixels, RGB |
| Weights in memory | 115 MB |
| GPU memory at the peak, 1 picture | 157 MB |
| GPU memory at the peak, 64 pictures at once | 533 MB |
| Browser demo, graphics chip of an Apple M3 Max | about 15 ms per picture |
| Browser demo, processor of an Apple M3 Max | about 0.5 s per picture |

GPU memory was measured in PyTorch in 32-bit floats and leaves out what PyTorch itself takes.

## Demo

Open **https://kishordgupta.github.io/vjepa-28.8m-q4/** (about 15 MB to load, with the model inside the page). Drop in a picture or use the camera. Everything runs in the browser and nothing is uploaded.

To use it without internet, download `index.html` (20.7 MB) and open it from your computer.

On 500 validation images it gave the same best match as the Python version on every one. It was tested in Chrome on a Mac. It uses the graphics chip where the browser supports WebGPU, and the processor otherwise.

## Files

| File | What it is |
|---|---|
| `index.html` | The demo: page, JavaScript and model in one file |
| `model.safetensors` | The model |
| `config.json` | Layer sizes and class names |

The same model is on Hugging Face: [kishor1123/vjepa-28.8m-q4](https://huggingface.co/kishor1123/vjepa-28.8m-q4).

## Limits

- The small size is for storage and download. Loading unpacks the weights to 32-bit floats.
- It only knows the 1,000 ImageNet-1K classes and always answers with one of them. It was tested on ImageNet-1K only.
- Training details are not described here.

## License

Built from Meta's [V-JEPA 2.1](https://github.com/facebookresearch/vjepa2) ViT-B and modified. V-JEPA is under the MIT license, included in `LICENSE`. The classifier was trained on ImageNet-1K, whose terms allow non-commercial research and education only.
