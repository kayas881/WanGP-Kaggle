# WanGP on Kaggle

[![Open in Kaggle](https://kaggle.com/static/images/open-in-kaggle.svg)](https://kaggle.com/kernels/welcome?src=https://github.com/kayas881/WanGP-Kaggle/blob/main/wangpp.ipynb)

This notebook runs [WanGP](https://github.com/deepbeepmeep/WanGP) on Kaggle's free T4 GPU. WanGP is a web page for making videos, pictures, speech and music with open models, built for graphics cards with little memory. The notebook installs it with settings that suit the T4 and gives you a link with a password.

https://github.com/user-attachments/assets/46d39d81-00dd-4fa5-8b18-5ad3dd5ab22b

*WanGP's page at work on Kaggle's T4: write a prompt, press Generate, watch the result. The 10 minutes of waiting, which include the model download, are sped up. GitHub starts videos muted, so switch the sound on to hear the result.*

> [!NOTE]
> Rewritten on 25 December 2026 for WanGP 24.01, and run on Kaggle's T4 the same day, both with the page and with `JOBS`: [results and times](#how-long-it-takes). Models other than Kandinsky 6 Lite and Z-Image Turbo haven't been tried yet. If something doesn't work, please [open an issue](https://github.com/kayas881/WanGP-Kaggle/issues/new) with the messages from the last cell.

## Start

1. Open the notebook with the badge above.
2. Under *Session options* on the right, set Accelerator to **GPU T4 x2** and turn Internet **on**. Kaggle asks for a verified phone number first.
3. Choose **Run All**. When the installation is done, a link and a password appear under the last cell.
4. Open the link, write a prompt and press **Generate**. The first use of a model downloads it, so the first result takes longest.

| Sign in with the password | WanGP opens |
|---|---|
| ![WanGP's sign-in page](images/wangp-sign-in.webp) | ![WanGP's page in the browser](images/wangp-page.webp) |

Results are saved in `/kaggle/working/outputs`. Download them before you stop the session, because Kaggle then empties its disk. To keep them for the next session instead, set *Persistence* to *Files only* in the same panel.

## What you can choose from

**WanGP 24.01 has 39 entries in its menu, with 197 models behind them:** 91 for video, 48 for pictures, 26 for music, speech and transcription, 28 for 3D and 4 for worlds. Many come in several versions, 341 in all.

https://github.com/user-attachments/assets/d4d01f39-de94-4e84-9687-0c718c55975d

*The whole menu, opened through the public link.*

Not all of them fit on a free T4. The next section lists some that suit it.

## Models that suit a T4

`START_MODEL` in the first cell decides what WanGP opens with. The menus at the top of its page switch to any other model.

| `START_MODEL` | What it makes | Download | Licence |
|---|---|---|---|
| `k6_lite_distill` | Kandinsky 6 Lite: 5-second videos with sound, 832×480, 10 steps | 17 GB | MIT |
| `ti2v_2_2_fastwan` | Wan 2.2 5B with FastWan: 5-second videos, 1280×704, 3 steps | 15 GB | Apache 2.0 |
| `minimax_h3_fl2va_pruned_pi_dwd_4step` | MiniMax H3: videos with sound, 832×480, 4 steps | 42 GB | [its own](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) |
| `z_image` | Z-Image Turbo: pictures, 8 steps | 11 GB | Apache 2.0 |
| `flux2_klein_4b` | FLUX.2 Klein 4B: makes and edits pictures, 4 steps | 9 GB | Apache 2.0 |

The three video models can also start from a picture. Any other name from WanGP's [`defaults`](https://github.com/deepbeepmeep/WanGP/tree/main/defaults) folder works as well.

Two licences to know about:

- **MiniMax H3** may not be used in the EU, the UK, South Korea or the USA, and neither may the videos it makes. Kaggle's servers could be in one of those places too. Anything you post in public has to say that it's machine-generated.
- **Qwen-Image 2.1**, which is also in WanGP's menus, is [for non-commercial use only](https://huggingface.co/Qwen/Qwen-Image-2.1/blob/main/LICENSE).

## Let it work in the background

Put jobs into `JOBS` in the first cell, and the notebook makes them one after the other, shows the results and stops. It doesn't open a link, so *Save & Run All* works too: Kaggle does the work while your browser is closed, and keeps the results with the saved version.

```python
JOBS = [
    {"model_type": "k6_lite_distill", "prompt": "A baker opens her shop at dawn, warm light, birdsong"},
    {"model_type": "z_image", "prompt": "A lighthouse on a cliff at dusk", "resolution": "1024x1024"},
]
```

A job can hold any of WanGP's settings. With `"video_length": 49`, for example, a video lasts 2 seconds instead of 5. To see the names of all settings, use *Export Settings to File* on its page. You can also fill WanGP's queue, save it with *Save Queue*, attach the file to the notebook with *Add Input*, and set `JOBS` to its path. The *Input* panel shows the path to copy.

## How long it takes

Measured on Kaggle on 25 December 2026:

| | Time |
|---|---|
| Installing WanGP | 1 min 49 s |
| `z_image`: a 1024×1024 picture | 2 min, including the 11 GB download |
| `k6_lite_distill`: a 2-second video, 832×480 | 5 min, including the 17 GB download |
| `k6_lite_distill`: a 5-second video, 832×480 | 10 min the first time, when the model is downloaded, then 8 min |

https://github.com/user-attachments/assets/396b9f46-f13d-4c51-84db-666b66579bd1

*The 5-second video from the table. It has sound too.*

The 5-second video used only about 3 GB of the T4's memory, so there's room for longer or larger ones. Time is the limit: its steps took three times as long as those of the 2-second video.

For comparison, one clip from the 14B model of Wan 2.2 took [11 minutes 40 seconds](https://github.com/kayas881/WanGP-Kaggle/blob/72a20785b3c542d98a966c8242b6a6ba4542ffb3/images/wan.jpeg) with the first version of this notebook, at 832×480 and 4 steps.

WanGP uses only one of the two T4s.

## Kaggle's limits

- **GPU hours:** [30 a week](https://www.kaggle.com/docs/efficient-gpu-usage), sometimes more, and [up to 12 at a time](https://www.kaggle.com/docs/notebooks). An open session uses them up even when nothing is being made, so stop it when you're done.
- **Memory:** 15 GB on each GPU and 30 GB of RAM.
- **Disk:** results can take up 20 GB. The models go to a temporary disk with more room, which is emptied after every session, so the next session downloads them again.
- **Rules:** Kaggle's [acceptable use policy](https://www.kaggle.com/aup) counts activity unrelated to data science and machine learning as abuse of its resources. It doesn't say whether a web page behind a link is fine. `JOBS` works without one.

## If something goes wrong

- **Black or noisy results, or errors about Triton or Sage:** tick *Advanced Mode*, open *Configs*, and set *Override Attention Mode* to *sdpa*. It's slower, but needs neither of them.
- **The session restarts, or WanGP stops with code -9:** the 30 GB of RAM ran out. Choose a smaller model. For MiniMax H3 there are also smaller versions of the part that reads the prompt, under *Text Encoder* in *Configs*. The notebook already picks a 15 GB one instead of the usual 27 GB.
- **The link stopped working:** stop the last cell and run it again for a new one. Your files stay.
- **A model asks you to accept its licence:** accept it on the model's Hugging Face page, make an access token there, and save it in Kaggle under *Add-ons > Secrets* with the name `HF_TOKEN`.

## Credits

[WanGP](https://github.com/deepbeepmeep/WanGP) is made by DeepBeepMeep and has [its own licence](https://github.com/deepbeepmeep/WanGP/blob/main/LICENSE.txt): it's free to use, but may not be sold or offered as a paid service. The models have their own licences too. The notebook in this repo is under the [MIT licence](LICENSE).

The first version, from December 2025 for WanGP 9.91, is [in the history](https://github.com/kayas881/WanGP-Kaggle/tree/72a20785b3c542d98a966c8242b6a6ba4542ffb3). This one was written and tested with Claude.
