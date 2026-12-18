<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dhruvkshah75/LatentZip/main/docs/images/logo-dark.png"><img src="https://raw.githubusercontent.com/dhruvkshah75/LatentZip/main/docs/images/logo-light.png" alt="LatentZip" width="180"></picture>

## The same photo quality in less than half the bits of JPEG

LatentZip is an image codec that learned to compress. A neural network turns a photo into a small grid of numbers, a second one predicts those numbers, and a range coder written in C++ packs what is left into a real `.lz` file. On the 24 Kodak photos it needs **53% fewer bits than JPEG** and **28% fewer than WebP** for the same PSNR.

**[Try the demo](https://dhruvkshah75.github.io/LatentZip/demo/)** or **[install it](https://github.com/dhruvkshah75/LatentZip/wiki/Install)**.

[![The demo page: the same photo of two parrots, 9.1 KB as LatentZip on the left and 9.0 KB as JPEG on the right. The JPEG shows large blocks and has lost most of its colour.](https://raw.githubusercontent.com/dhruvkshah75/LatentZip/main/docs/images/demo-compare.png)](https://github.com/dhruvkshah75/LatentZip/wiki/Web-demo)

**Both sides are the same photo at the same tiny file size, about 9 KB.** This is not how JPEG normally looks: at its usual quality (75) it looks fine, but this photo then takes 42 KB. The image shows what each format can do with only 9 KB. To match the left side, JPEG needs about 28 KB, three times as much.

## What you get

- **A real codec, not an estimate.** Photos become files and files become photos. Real file sizes are within 0.6% of what the model predicts.
- **Files that decode the same everywhere we tested.** All 96 test files written with a GPU decode to exactly the same numbers on a CPU.
- **Everything written from scratch.** The networks, the probability models, the training loop, the integer tables and the range coder. The only learned parts are the weights, trained on 800 photos.

## Results in short

| Quality | Bits per pixel | PSNR | MS-SSIM | Average file, 768 × 512 photo |
|---|---|---|---|---|
| 1 | 0.256 | 30.28 dB | 0.952 | 12.6 KB |
| 2 | 0.379 | 31.68 dB | 0.967 | 18.6 KB |
| 3 | 0.546 | 33.45 dB | 0.978 | 26.9 KB |
| 4 | 0.760 | 34.79 dB | 0.985 | 37.4 KB |

Averages over the 24 Kodak photos, from real files. [All results](https://github.com/dhruvkshah75/LatentZip/wiki/Size-and-quality)

## Where to go next

| If you want to | Read |
|---|---|
| Compress a photo now | [Install](https://github.com/dhruvkshah75/LatentZip/wiki/Install), then [Command line](https://github.com/dhruvkshah75/LatentZip/wiki/Command-line) |
| Understand the idea in five minutes | [The big picture](https://github.com/dhruvkshah75/LatentZip/wiki/The-big-picture) |
| Know exactly what is in a file | [The .lz file format](https://github.com/dhruvkshah75/LatentZip/wiki/The-lz-file-format) |
| See how well it works, and where it does not | [Size and quality](https://github.com/dhruvkshah75/LatentZip/wiki/Size-and-quality) and [Limits](https://github.com/dhruvkshah75/LatentZip/wiki/Limits) |
| Train your own, or change the code | [Train a model](https://github.com/dhruvkshah75/LatentZip/wiki/Train-a-model) and the [Project guide](https://github.com/dhruvkshah75/LatentZip/wiki/Project-guide) |
