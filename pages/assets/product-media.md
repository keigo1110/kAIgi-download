# What should we track next?

The Japanese and English editions of the kAIgi film follow a meeting, a paper, a return to the recording and the first lines of an experiment plan. The meeting and the illustrated Codex exchange are fictional demonstration content. The findings come from a published study.

## Research source

Keigo Minamida, Koya Dendo, Yuto Nakamura, and Jun Rekimoto. *Warping the Workspace: Expanding Visual Access with Adjustable Reach Mapping for Humanoid Teleoperation*. UIST Adjunct, 2026. [Published paper](https://doi.org/10.1145/3830397.3841893) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

The film and site crop and reframe the paper, including Figures 1 and 3 and Table 1. The animation highlights two cells. In this sample, 23 of 24 trials were completed with Global Zoom. Six of eight participants preferred Focus+Context. The denominators count trials and people, respectively. Apple Translation provided the Japanese text shown beside the English source in kAIgi.

## How the scenes were made

The native macOS views were captured from a signed development build of kAIgi 0.7.8 with isolated libraries and networking disabled. Each edition uses its own staged recording and transcript. Cuts shorten pauses and remove empty space. The pointer, highlights and transitions guide the eye.

| Start | On screen |
| --- | --- |
| 0:00 | The researcher asks what to record. The two-column transcript shows the microphone at 00:04 and system audio at 00:09. |
| 0:09 | A title is entered in the Library. The edit cuts to a copy of the published PDF already imported for the demo, then moves from the translated paragraph to the table. |
| 0:28 | Ask searches the recordings. Selecting the second timestamp reveals the reply at 00:09. The recording opens at the source passage. |
| 0:40 | A typeset example shows a Codex draft grounded in that passage and Table 1. The prompt and response were scripted. |

For each edition, a local `kaigi context` search restricted to recordings also returned both excerpts, using “記録” or “record”. The draft separates task completions from the participants’ preferred display.

The posters combine excerpts from the reader and recording. The site’s recording illustrations reframe the native toolbar, transcript columns and waveform. The Library and Ask stills show the same demo material. The separate saved-note illustrations (`product-notes*.webp`) use a fictional reading document from kAIgi 0.5.5.

## Sound and delivery

The developer authorized local speech synthesis from his own voice for both editions, using [Irodori-TTS](https://huggingface.co/Aratako/Irodori-TTS-v4.1-Small) in Japanese and [Qwen3-TTS](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-Base) in English. The score and sound effects were created for this film. Each 50-second edition contains 1920 × 1080 H.264 video at 30 fps and 48 kHz stereo AAC. The WebVTT files follow the spoken lines. Both films share the same chapter and caption timings.

- [日本語版](../?film=ja#film) · [日本語字幕](./kaigi-introduction-ja.vtt)
- [English edition](../?film=en#film) · [English captions](./kaigi-introduction-en.vtt)
