# Cicero Voice Model

![Cicero](docs/cover.png)

The voice behind **Cicero**, the book reader narrator. An 82-million-parameter
text-to-speech model with 54 voices across 8-9 languages, small enough to run
on a phone, good enough to read you a whole book.

**Download the weights:** [latest release](https://github.com/SimoesCTT/cicero-model/releases/latest)
**Get the Android app:** [Cicero Reader](https://github.com/SimoesCTT/cicero-reader/releases/latest)
**Page:** https://simoesctt.github.io/cicero-model/

## Model card

| | |
|---|---|
| Parameters | 82M |
| Weights | `cicero-v1_0.pth` (about 327 MB fp32; quantized builds about 86-109 MB) |
| Voices | 54 voice packs (`voices/*.pt`) |
| Languages | English (US/UK), Spanish, French, Hindi, Italian, Japanese, Portuguese, Chinese |
| Sample rate | 24 kHz |
| Licence | Apache License 2.0 (see LICENSE and ATTRIBUTION.md) |
| Base | StyleTTS 2 architecture family (see ATTRIBUTION.md) |

## Benchmarks

Published evaluations of the underlying model (sources in ATTRIBUTION.md):

- **Artificial Analysis Speech Arena:** Elo about **1060**, level with
  Amazon Polly Generative, ahead of many far larger commercial voices.
- **TTS Arena:** top-ranked open model of its size class at release.
- **Adoption:** reported about **13.8 million downloads in a month** on the
  model hub - the most-used small open TTS model in the world.
- Runs in real time on CPU; no GPU required for narration.

## Download

Release assets:

- `cicero-v1_0.pth` - the model weights
- `cicero-voices.zip` - all 54 voice packs
- `config.json` - model configuration (also in this repo)
- `SHA256SUMS.txt` - checksums

```bash
curl -LO https://github.com/SimoesCTT/cicero-model/releases/latest/download/cicero-v1_0.pth
curl -LO https://github.com/SimoesCTT/cicero-model/releases/latest/download/cicero-voices.zip
unzip cicero-voices.zip
```

## Voices

**Default narrator: The Orator** - a deep, epic male preset (deep British
male base, slowed to 0.92x and lowered) in the spirit of the great screen
orators of the classical epic era. An original preset, not a clone of any
actor or celebrity. Sample audio for the main voices is on the page:
https://simoesctt.github.io/cicero-model/

Main voices: The Orator (default), Heart (American F, grade A), Bella
(American F, A-), Nicole (American F, B-), Emma (British F, B-), George
(British M), Michael, Fenrir and Puck (American M), Sarah (American F).

All 54: American English - Heart, Bella, Nicole, Aoede, Kore, Sarah, Alloy,
Nova, Sky, Jessica, River, Fenrir, Michael, Puck, Echo, Eric, Liam, Onyx,
Adam, Santa. British English - Emma, Isabella, Alice, Lily, Fable, George,
Lewis, Daniel. Spanish - Dora, Alex, Santa. French - Siwis. Hindi - Alpha,
Beta, Omega, Psi. Italian - Sara, Nicola. Japanese - Alpha, Gongitsune,
Tebukuro, Nezumi, Kumo. Brazilian Portuguese - Dora, Alex, Santa. Mandarin
Chinese - Xiaobei, Xiaoni, Xiaoxiao, Xiaoyi, Yunjian, Yunxi, Yunxia, Yunyang.

## Use it

The easy way is the **Cicero Android app**: import an EPUB, PDF or text book,
press play, and listen chapter by chapter, fully on-device.
Free 20 minutes a day; **Cicero Pro US$9/month** for unlimited narration and
audio export. **Subscribe to Cicero Pro (US$9/month):** [Stripe checkout](https://buy.stripe.com/14AdR21Ujf8t7ZL1rlbbG0z) or [Payhip](https://payhip.com/b/EV8B5). Your monthly unlock code is emailed after payment.

Developers may use the weights under Apache 2.0, including commercially,
keeping the licence and attribution notices.

## Honest limits

- English voices are the strongest; other languages vary by voice pack.
- Long-form narration quality depends on text chunking; the Cicero app
  handles chapter and sentence chunking for you.
- This is a mirror and packaging of the upstream model under its licence,
  not a retrain. See ATTRIBUTION.md.

Built and packaged by Americo Simoes (OLYSSIPO). Support: amexsimoes@gmail.com
