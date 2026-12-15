# Pashto OCR Dataset: printed text, handwriting and document scans

The PashtoAI Vision Corpus is an open dataset for Pashto OCR (optical character recognition). It has 46,957 labelled image and text pairs, plus 30,182 handwriting, notebook, page and PDF files.

د پښتو او سي ار ډیټاسېټ: چاپي متن، لاسلیک او اسناد، د پښتو لیکنې د پېژندنې لپاره.

**Download:** [PashtoAI Vision Corpus on the Mozilla Data Collective](https://mozilladatacollective.com/datasets/cmw24fhe1000o07nxyqhcm3vi) (free account needed; licence and terms are on that page).

## What's in it

| Part | Size |
|---|---|
| Labelled image and text pairs (lines and words) | 46,957 |
| Handwriting, notebooks, pages and PDF scans | 30,182 files |

## Good for

- Training and testing Pashto OCR models (Tesseract, TrOCR, PaddleOCR, Donut and others)
- Pashto handwriting recognition
- Digitising Pashto books, newspapers and documents

## Tips

- Clean the text labels with [pashto-text-normalizer](https://github.com/JandadJahani/pashto-text-normalizer) so that ك/ک, ى/ی and گ/ګ don't count as different letters.
- Report character error rate (CER). Pashto spelling varies, so word error rate alone is harsh.
- Keep printed and handwritten results separate; handwriting is much harder.

## More Pashto data

- [All my Pashto datasets](https://github.com/JandadJahani/pashto-datasets): speech, TTS, audio-visual, OCR, plus other open Pashto resources
- [Pashto speech datasets](https://github.com/JandadJahani/pashto-speech-dataset)
- [Pashto TTS datasets](https://github.com/JandadJahani/pashto-tts-dataset)

## Who made it

Pashto AI and the Digital Pashto Association, led by [Jandad Jahani](https://jandadjahani.github.io). Questions or ideas: open an issue, or ask in [Discussions](https://github.com/JandadJahani/pashto-datasets/discussions).

Keywords: Pashto OCR, Pashto OCR dataset, Pashto handwriting dataset, Pashto text recognition, Pashto document scans, Pushto OCR, پښتو او سي ار، د پښتو لاسلیک ډیټاسېټ.
