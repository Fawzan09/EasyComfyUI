# 🎨 EasyComfyUI — ComfyUI on Google Colab & Kaggle (No Coding Needed)

A simple, ready-to-run notebook for running **ComfyUI**
(Stable Diffusion / FLUX image generation) on a free GPU — no coding
experience required. Just click ▶️ on each cell in order.

**Two versions in one package:** the original **Google Colab** notebook, and a
new **Kaggle** notebook — see the [Kaggle guide](#kaggle-guide) below.

---

## 🆕 What's New
**V5** : Kaggle version + more reliable downloads
- **Now on Kaggle too** — a second notebook built for Kaggle's free GPU
  (T4 ×2). Full walkthrough: [Kaggle guide](#kaggle-guide).
- **Custom commands (Colab & Kaggle)** — add your own ComfyUI launch options,
  including fixes to try for memory problems. See
  [Custom commands](#custom-commands).
- **One Settings cell (Kaggle)** — type your links after a colon, no quotes and
  no code. Mistakes are explained in plain words instead of crashing.
- **Keep your add-ons & workflows (Kaggle)** — optional auto-save with Kaggle's
  Persistence, so they're back next session.
- **📦 Zip my images (Kaggle)** — one cell packs all your images into a single
  zip you can download, and a **🧹 cell** deletes the zip again afterwards.
- **More forgiving download boxes (Kaggle)** — separate links with commas,
  spaces or new lines; a download that got cut off is resumed instead of being
  mistaken for a finished file; and if some links fail you get a clear list at
  the end.

**V4** : https://buymeacoffee.com/fawzan/easycomfyui-v4-faster-smoother-beginner-friendly-non-tech-users
- **Faster setup** — models and add-ons install and restore much quicker
  than before.
- **Two links every time** — you now get both a Cloudflare and a
  Localtunnel link when you launch, so if one won't open, just try the
  other. (An optional third link via ngrok is also available.)
- **Nothing gets lost** — your generated images always save to your
  Google Drive, and your installed add-ons/workflows now back up and
  restore properly every time.
- **Download from Civitai too** — a new optional step lets you grab
  checkpoints, LoRAs, embeddings, ControlNets, VAEs, upscalers, and
  hypernetworks straight from Civitai, alongside the usual Hugging Face
  downloads.
- **Fewer scary error messages** — if a step is skipped or a box is left
  empty, you now get a plain, friendly message instead of a big red
  error block.
- **Smoother, more stable generations** — fixed an issue that could make
  image generation stall or run much slower than it should.

---

## 🔎 Restore & Upscale Examples

Old, blurry, or low-resolution photos restored and upscaled — original on
the left, result on the right.

<table>
  <tr>
    <td align="center"><b>Before</b></td>
    <td align="center"><b>After</b></td>
    <td align="center"><b>Before</b></td>
    <td align="center"><b>After</b></td>
  </tr>
  <tr>
    <td><img src="img/or1.jpg" width="200"></td>
    <td><img src="img/r1.png" width="200"></td>
    <td><img src="img/or2.jpg" width="200"></td>
    <td><img src="img/r2.png" width="200"></td>
  </tr>
  <tr>
    <td><img src="img/or3.jpg" width="200"></td>
    <td><img src="img/r3.png" width="200"></td>
    <td><img src="img/or4.jpg" width="200"></td>
    <td><img src="img/r4.png" width="200"></td>
  </tr>
</table>

### Upscale Quality: Original → 2K → 4K

<table>
  <tr>
    <td align="center"><b>Original</b></td>
    <td align="center"><b>Restored</b></td>
    <td align="center"><b>2K</b></td>
    <td align="center"><b>4K</b></td>
  </tr>
  <tr>
    <td><img src="img/or1.jpg" width="200"></td>
    <td><img src="img/r1.png" width="200"></td>
    <td><img src="img/2k1.png" width="200"></td>
    <td><img src="img/4k.png" width="200"></td>
  </tr>
  <tr>
    <td><img src="img/or2.jpg" width="200"></td>
    <td><img src="img/r2.png" width="200"></td>
    <td><img src="img/2k2.png" width="200"></td>
    <td>—</td>
  </tr>
  <tr>
    <td><img src="img/or3.jpg" width="200"></td>
    <td><img src="img/r3.png" width="200"></td>
    <td><img src="img/2k3.png" width="200"></td>
    <td>—</td>
  </tr>
</table>

<img src="img/collage.png" width="800">

---

## 🖼️ Example Edits (Before → After)

A quick look at the kind of targeted, single-element edits this pipeline can pull off — everything else in the photo stays untouched.

**Original:**

<img src="img/og1.jpg" width="400">

**Edits:**

<table>
  <tr>
    <td align="center"><b>Removed Eyeglasses</b><br><img src="img/removeeyeglass.png" width="400"></td>
    <td align="center"><b>Changed Hairstyle</b><br><img src="img/changehairstyle.png" width="400"></td>
  </tr>
  <tr>
    <td align="center"><b>Replaced Shirt</b><br><img src="img/replaceshirt.png" width="400"></td>
    <td align="center"><b>Changed Background</b><br><img src="img/changebg.png" width="400"></td>
  </tr>
</table>

---

## 🛒 Get This Notebook

👉 **[Purchase EasyComfyUI here](https://buymeacoffee.com/fawzan/e/570955)**

---

## ☕ Thank You for Your Purchase!

Thanks for buying this notebook — your support helps keep it maintained
and updated. If you'd like to support future updates even further:

<a href="https://www.buymeacoffee.com/fawzan" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" style="height: 60px !important;width: 217px !important;" ></a>

---

## 📋 What You Need (Colab)

- A Google account (for Google Colab and Google Drive)
- A free Google Colab session with a GPU (Colab assigns this automatically)
- That's it — everything else is handled by the notebook

---

## ⚠️ Good to Know: Free Colab Limits

This notebook runs great on Google Colab's **free tier**, but free Colab
comes with some limits that are outside this notebook's control:

- **GPU availability isn't guaranteed.** Google allocates free GPUs based
  on demand — during busy periods you may be given a CPU-only session, or
  asked to wait. If that happens, just try again later.
- **Sessions have a maximum lifetime** (roughly 12 hours) and will
  disconnect once reached, no matter what. The "Keep Colab Awake" cell
  only prevents *idle* disconnects — it can't extend this hard limit.
- **Idle disconnects still depend on the browser tab staying open.**
  Closing the tab, or your computer sleeping, will end the session even
  with keep-alive running.
- Heavy free-tier usage over time may lead to Google temporarily limiting
  your GPU access for a while. This resets on its own after some time.

None of this is a bug in the notebook — it's simply how Google's free tier
works. If you need longer, uninterrupted sessions, consider Colab Pro.

---

## 🚀 How to Use — Step by Step (Colab)

### Step 1: Setup
Click ▶️ on the **Step 1: Setup** cell. It will:
- Ask you to connect your Google Drive — click **"Connect to Google Drive"**
  and allow access when prompted.
- Download and install ComfyUI, plus all required components.
- Restore any add-ons or saved workflows from a previous session (if any).

There's a **`check_for_updates`** checkbox above the cell — leave it
**unchecked** for a faster setup (the default), or **check it** if you want
Step 1 to also pull the latest updates for ComfyUI itself and
ComfyUI-Manager before continuing.

Wait for the message:
```
✅ Setup complete! Continue to Step 2 (download models) or Step 3 (launch).
```

> **Tip:** If you see a few warning lines during setup, that's usually fine —
> only worry if the cell stops with a red error and no ✅ at the end.

### Step 1b: Keep Colab Awake (Optional but recommended)
Run this cell once after Step 1 if you're planning a long session. It
periodically clicks Colab's own "Connect" button in the background, which
counts as activity and helps prevent Colab from disconnecting an idle tab.
Leave the browser tab open in the background while you work.

### Step 2: Download Models
Paste direct download links into the boxes for whichever model types you
need (checkpoints, UNET/diffusion models, VAE, CLIP, LoRAs, ControlNet,
upscale models, embeddings, CLIP Vision). You can also paste GitHub links
for custom nodes you want installed.

#### ✅ Recommended: FLUX.2 [klein] 9B (works well on the free Colab GPU)

Paste these into the matching Step 2 boxes to get started with a proven,
tested setup:

| Box | Link |
|---|---|
| **UNET / diffusion model** | `https://huggingface.co/black-forest-labs/FLUX.2-klein-9b-fp8/resolve/main/flux-2-klein-9b-fp8.safetensors` |
| **CLIP / text encoder** | `https://huggingface.co/Comfy-Org/vae-text-encorder-for-flux-klein-9b/resolve/main/split_files/text_encoders/qwen_3_8b_fp8mixed.safetensors` |
| **VAE** | `https://huggingface.co/Comfy-Org/flux2-dev/resolve/main/split_files/vae/flux2-vae.safetensors` |

This combination (diffusion model + text encoder + VAE loaded one at a
time via ComfyUI's split loaders) fits comfortably within a free-tier T4
GPU's ~15GB VRAM, even though the model's own official spec sheet quotes
~29GB — that figure assumes loading everything at once in full precision,
which isn't how ComfyUI runs it here.

#### 🧩 Can I use other models?

**Yes.** You are not limited to the models listed above. This notebook
works with **any model that is compatible with ComfyUI** — Stable
Diffusion 1.5/XL checkpoints, other FLUX variants, custom fine-tunes,
LoRAs, ControlNets, and community models from sites like Hugging Face or
Civitai. Just paste the model's direct `.safetensors` (or similar) file
link into the matching box in Step 2.

The only real limit is your **Colab GPU's VRAM**:
- Free-tier Colab typically gives a **T4 GPU (~15GB VRAM)**.
- A model (or the largest single component you load at once) generally
  needs to be smaller than that to run without errors.
- If a model is too large, ComfyUI may fail to load it, run very slowly,
  or crash with an out-of-memory error — in that case, look for a smaller
  or quantized (FP8/GGUF) version of the same model instead.
- If you have a paid Colab plan with a bigger GPU (A100, etc.), you can
  use much larger models too — just select **"High VRAM (A100 only)"** in
  Step 3.

- Leave any box empty to skip it.
- **You can put multiple links in one box** — separate them with a new line
  **or a comma (`,`)**. For example, in the LoRAs box:
  ```
  https://huggingface.co/example/lora-one.safetensors,https://huggingface.co/example/lora-two.safetensors
  ```
  All links in that box will be downloaded in one go.
- Already-downloaded files are automatically skipped on re-runs.
- If a model requires a Hugging Face token, either paste it into the token
  box, or (recommended) save it once as a Colab Secret named `HF_TOKEN`
  (click the 🔑 key icon in the left sidebar) so you never have to paste it
  again.

### Step 2b: Download from Civitai (Optional)
Civitai hosts several kinds of models beyond just checkpoints and LoRAs -
this step covers the ones ComfyUI supports natively, each with its own
box: **checkpoints, LoRAs, embeddings, ControlNets, VAEs, upscalers, and
hypernetworks**. Paste one or more links into the matching box, separated
by new lines or commas (same as the other download boxes in Step 2).
Leave everything empty to skip this cell entirely.

**Set up your API key first (recommended, more secure than pasting it):**
1. Go to civitai.com → Account Settings → API Keys, and generate one.
2. In Colab, click the 🔑 key icon in the left sidebar.
3. Add a new secret named exactly `CIVITAI_TOKEN`, paste your key as the
   value, and turn on "Notebook access" for it.

You can also paste the key directly into the box above the cell instead,
but the Secret method is safer — it's never saved inside the notebook
file itself, so it stays private even if you share the notebook.

Filenames are picked up automatically from Civitai, and already
downloaded files are skipped automatically on re-runs.

### Step 3: Launch ComfyUI
Choose a memory profile:
- **Low VRAM** — safest default, works well on the free-tier GPU.
- **High VRAM (A100 only)** — only use this if you have a paid Colab plan
  with an A100 GPU.

Click ▶️ and wait. After ComfyUI starts, you'll see **two links** printed:

```
✅ Cloudflare link:   https://xxxxx.trycloudflare.com
✅ Localtunnel link:  https://xxxxx.loca.lt
```

Click the **Cloudflare link** first. If it works, you're done — enjoy!

#### 🧪 Optional: a third link via ngrok
There's also an **"Also try ngrok"** checkbox in Step 3, off by default.
If you turn it on, you'll need an ngrok authtoken (free signup at
ngrok.com), added either as a Colab Secret named `NGROK_TOKEN` or pasted
into the box next to the checkbox. A third link will then print alongside
the other two.

💡 **Worth trying:** some users have found the ngrok link opens noticeably
*faster* than the Cloudflare link. Results can vary by account/region
though — community reports also describe ngrok's free tier as sometimes
unstable with ComfyUI specifically, so treat it as a good option to test
for yourself rather than a guaranteed upgrade.

<a id="custom-commands"></a>
#### 🛠️ Custom commands (optional)

Most people can skip this. Leave `custom_args` empty and run as usual.

**How to use**
- **Colab:** type your command in the `custom_args` box in Step 3, then run Step 3.
- **Kaggle:** type it on the `custom_args:` line in the ⚙️ Settings cell, run that
  cell, then run Step 3.

**Having memory trouble?**

| Problem | Command to try |
|---|---|
| `CUDA out of memory` (GPU memory is full) | `--disable-smart-memory` |
| Cell stops by itself, or RAM runs out | `--cache-none` (slower) |

Try one at a time. These can help, but very large models may still not fit.

**Other useful commands**

| Command | What it does |
|---|---|
| `--reserve-vram 1` | Keeps 1 GB of GPU memory free |
| `--preview-method none` | Turns off the live preview |
| `--fp16-vae` | Uses less memory for the final image (may give black images) |

**Remember**
- Type commands exactly as shown, with `--` at the start and no space after it.
- Put a space between commands: `--disable-smart-memory --reserve-vram 1`
- Don't add `--lowvram`, `--highvram`, `--normalvram`, `--novram`, `--gpu-only` or
  `--cpu`. The memory profile already handles this.
- If ComfyUI doesn't start, clear `custom_args` and run Step 3 again.

### Step 4: Save Your Work (Optional, but do this before closing)
Before you close the Colab tab, run the **Step 4: Save** cell. This backs
up your installed add-ons and saved workflows to your Google Drive, so
they're automatically restored the next time you run Step 1. If you skip
this, anything you installed or built this session will be lost.

---

## 🧩 Troubleshooting: A Custom Node Fails to Load

If you see an error in the Step 3 logs that looks like this:

```
FileNotFoundError: [Errno 2] No such file or directory: '.../custom_nodes/<some-node-name>/__init__.py'
```

This means that add-on's backup on your Google Drive is incomplete (a
file is missing), often because a previous session's Step 4 backup was
interrupted partway through (for example, if Colab disconnected while it
was saving). Fix it like this:

1. **Remove the broken copy in both places** — run a new cell with:
   ```python
   import shutil, os
   node_name = "PUT_THE_BROKEN_NODE_NAME_HERE"
   shutil.rmtree(f"/content/ComfyUI/custom_nodes/{node_name}", ignore_errors=True)
   shutil.rmtree(f"{DRIVE_DIR}/saved_custom_nodes/{node_name}", ignore_errors=True)
   ```
   (Replace `PUT_THE_BROKEN_NODE_NAME_HERE` with the folder name shown in
   the error message.)
2. **Reinstall it fresh** — paste that add-on's GitHub link into the
   "custom node repo links" box in Step 2 and run it again.
3. **Re-run Step 3**, confirm the error is gone, then **run Step 4** to
   save a complete, working copy back to Drive this time.

---

<a id="cloudflare-troubleshooting"></a>
## 🌐 Troubleshooting: Cloudflare Link Not Opening

Sometimes the Cloudflare link shows a browser error like:

```
This site can't be reached
DNS_PROBE_FINISHED_NXDOMAIN
```

This is a known quirk of Cloudflare's free tunnel service, not a problem
with the notebook itself. Try these steps **in order**:

**1. The drag-and-drop retry trick**
1. Open a **new browser tab**.
2. Go back to the Colab output and **select the Cloudflare link text**,
   then **drag it into the new tab's address bar** (instead of clicking it
   directly).
3. It will likely show the same DNS error the first time — that's expected.
4. Click once inside the **address bar** to select/highlight the link text
   that's already there.
5. Press **Enter**.
6. This second attempt often succeeds, even though the first one failed.

**2. Wait and retry**
If step 1 doesn't work, wait about 30–60 seconds (tunnel links sometimes
take a moment to fully register) and try opening the link again.

**3. Restart and re-run everything**
If it's still not working:
1. In Colab, go to **Runtime → Restart session**.
2. Re-run **all cells from the top**, in order (Step 1 → Step 2, if needed
   → Step 3).
3. Try the new Cloudflare link that gets printed.

**4. Use the Localtunnel link instead**
If the Cloudflare link still won't open after trying all of the above, use
the **Localtunnel link** printed alongside it instead:
- Open the Localtunnel link.
- It will show a **"Tunnel Password"** page first — this is normal.
- Click the link/button shown on that page (it auto-fills the required
  value) to continue through to ComfyUI.

> If **neither** link works at all, double-check that the Step 3 cell is
> still actively running (scroll up — you should see live logs streaming).
> If the cell stopped, restart it and wait for new links to be printed.

---

<a id="kaggle-guide"></a>
## 🟦 EasyComfyUI on Kaggle — Detailed Guide

Prefer Kaggle over Colab? This package also includes a **Kaggle version** of the
notebook (the file whose name ends with `_Kaggle.ipynb`). It does the same job —
runs **ComfyUI** on a free GPU — but it is set up the Kaggle way: a single
**⚙️ Settings** cell where you type your links, then a few "press ▶ and wait" steps
with the code hidden.

**Jump to:**
[Colab or Kaggle?](#kg-which) ·
[Before you start](#kg-start) ·
[Set up the notebook](#kg-setup) ·
[How to run a cell](#kg-run) ·
[Step by step](#kg-steps) ·
[Keeping your stuff](#kg-keep) ·
[Where everything is saved](#kg-folders) ·
[**Kaggle's rules & limits**](#kg-rules) ·
[Troubleshooting](#kg-trouble) ·
[Kaggle FAQ](#kg-faq)

> **Important:** use the **Kaggle file on Kaggle** and the **Colab file on Colab**.
> They are not interchangeable (the Colab one expects Google Drive, the Kaggle one
> does not use it).

---

<a id="kg-which"></a>
### 1️⃣ Colab or Kaggle — which one should I use?

| | **Google Colab** | **Kaggle** |
|---|---|---|
| Free GPU | A T4 *when available* (not guaranteed) | **T4 ×2** or P100 (you pick; T4 ×2 recommended) |
| Weekly allowance | No fixed number — Google decides | Roughly **30 GPU hours per week** (a visible quota; can change) |
| Longest session | About 12 hours | About 12 hours |
| Where your stuff is saved | Your Google Drive | Kaggle's own folders (no Google Drive) |
| How you run it | Colab forms with checkboxes | A **⚙️ Settings** cell + hidden step cells |
| Account | Google account | Kaggle account (**phone verification needed**) |

*Numbers are approximate and Kaggle/Google can change them at any time — check your
own account for the exact quota.*

**Simple rule of thumb:** if Colab didn't give you a GPU today, or you ran out of
Colab time, Kaggle is a good second option. If you want everything to land
automatically in Google Drive, stay with Colab.

---

<a id="kg-start"></a>
### 2️⃣ Before you start

You need:
- A free **Kaggle account** (kaggle.com).
- Your **phone number verified** on that account. Kaggle asks for this before it lets
  you turn on a **GPU** and **Internet** for a notebook.
- That's it. Hugging Face / Civitai / ngrok keys are **optional** (only for gated
  models, Civitai downloads, or a third link).

> ⚠️ Please also read [Kaggle's rules & limits](#kg-rules) below — they are Kaggle's
> rules, not ours, and they matter.

---

<a id="kg-setup"></a>
### 3️⃣ Set up the notebook (one time)

**A. Import it**
1. Log in to Kaggle → click **Create → New Notebook**.
2. In the notebook, open the **File** menu → **Import Notebook** and upload the
   `…_Kaggle.ipynb` file. (Menu names can look slightly different as Kaggle updates
   its editor.)

**B. Turn on the right options** — in the right-hand panel / **Settings** menu:

| Option | Set it to | Why |
|---|---|---|
| **Internet** | **On** | Without it nothing can be downloaded. If Kaggle won't let you, verify your phone number first. |
| **Accelerator** | **GPU T4 ×2** | Gives you a GPU. Avoid *P100* — newer PyTorch builds may not support it. ComfyUI uses one GPU at a time; that's normal. |
| **Persistence** | **Files only** *(optional but recommended)* | Lets your add-ons / workflows / settings survive to the next session. See [Keeping your stuff](#kg-keep). Turn it on **before** your session ends. |

**C. (Optional) Save your keys as Secrets** — *Add-ons → Secrets*:
add any of these, and make sure each one is **attached** to the notebook:

| Secret name | When you need it |
|---|---|
| `HF_TOKEN` | Only for gated Hugging Face models |
| `CIVITAI_TOKEN` | Only for Civitai downloads (Step 2b) |
| `NGROK_TOKEN` | Only if you want a third (ngrok) link |

Secrets are safer than typing keys into the Settings cell — a key typed into a cell
travels with the notebook if you ever share it.

---

<a id="kg-run"></a>
### 4️⃣ How to run a cell (the code is hidden on purpose)

The step cells show only a title — you don't need to read the code.

1. **Click the cell** to select it.
2. Press **▶ Run** in the top toolbar (or **Shift + Enter**).
3. Wait until it finishes (the ✅ message appears) before running the next one.

The very first cell you run starts the session — the toolbar shows
*"Draft Session off (run a cell to start)"* until then, so give it a minute.

Good to know:
- Run the cells **one at a time, in order**.
- **Do not** use *Run All* or *Save Version → Save & Run All*. Step 3 keeps ComfyUI
  running on purpose, so it would never finish.
- Want to peek at the code? Click the small arrow icon next to a cell's title to
  expand it.
- If a cell's own little ▶ button doesn't show up, just select the cell and use the
  toolbar ▶ or Shift + Enter.

---

<a id="kg-steps"></a>
### 5️⃣ Step by step

#### ⚙️ Settings cell — type your choices (run this first)

This is the only cell you edit. Everything is written as **`name: value`** —
**no quotes needed**. Leave a line empty to skip it. Lines starting with `#` are
notes.

```
checkpoint_links:
unet_links: https://huggingface.co/black-forest-labs/FLUX.2-klein-9b-fp8/resolve/main/flux-2-klein-9b-fp8.safetensors
vae_links: https://huggingface.co/Comfy-Org/flux2-dev/resolve/main/split_files/vae/flux2-vae.safetensors
clip_links: https://huggingface.co/Comfy-Org/vae-text-encorder-for-flux-klein-9b/resolve/main/split_files/text_encoders/qwen_3_8b_fp8mixed.safetensors
lora_links:
```

The three links above are the same recommended **FLUX.2 [klein] 9B** setup from the
Colab guide. Kaggle's T4 is the same GPU type as free Colab's (16 GB each), so it is
a good place to start — but, as with any model, if it runs out of memory, pick a
smaller or quantized (FP8 / GGUF) one.

Tips for the Settings cell:
- **Several links in one box?** Separate them with a comma, a space, or put each on
  its own line — all of these work. A box can also appear twice; both are kept.
- Names aren't picky about capital letters (`LoRA_Links:` works too).
- If you make a typo, the cell tells you, e.g. *"⚠️ Didn't understand this line … did
  you mean 'lora_links'?"* — everything else still gets applied.
- After you press ▶ you should see **✅ Settings saved** and a short summary
  (e.g. *"lora_links: 2 link(s)"*). With no links at all it says that's fine.
- Changed your mind later? Edit the cell and **run it again** before the step that
  uses the new value.

All the options in this cell:

| Setting | What it does |
|---|---|
| `check_for_updates` | `yes` = also update ComfyUI and your add-ons in Step 1. `no` = faster (default). |
| `*_links` (Step 2 boxes) | Direct download links: checkpoints, UNET, VAE, CLIP, LoRAs, ControlNet, upscale models, embeddings, CLIP Vision, and GitHub links for custom nodes. |
| `huggingface_token` | Only for gated Hugging Face models (or use the `HF_TOKEN` Secret). |
| `civitai_*_links` | Step 2b: checkpoints, LoRAs, embeddings, ControlNets, VAEs, upscalers, hypernetworks from Civitai. |
| `civitai_token_manual` | Your Civitai key (safer: the `CIVITAI_TOKEN` Secret). |
| `gpu_memory_profile` | `Low VRAM` (use this on Kaggle) or `High VRAM`. |
| `show_live_preview` | `yes` / `no` — live preview while an image generates. |
| `custom_args` | Extra ComfyUI launch commands, all on one line. See [Custom commands](#custom-commands). |
| `also_try_ngrok` / `ngrok_token_manual` | Optional third link (needs an ngrok token / Secret). |
| `keep_between_sessions` | `yes` = auto-save add-ons, workflows and ComfyUI settings (needs Persistence). See [Keeping your stuff](#kg-keep). |

#### 🧩 Step 1: Setup
Select the cell and run it. It checks your GPU, downloads ComfyUI and everything it
needs, and restores anything you saved in an earlier session. You should see a line
like **`🖥️ GPU: Tesla T4`** and, at the end:

```
✅ Setup complete! Continue to Step 2 (download models) or Step 3 (launch).
```

Take a look at any ⚠️ lines:
- **"Internet is OFF…"** → turn Internet on in Settings and run Step 1 again.
- **"No GPU found…"** → set the Accelerator to **GPU T4 ×2**, then run Step 1 again.
- **A P100 warning** → switch to T4 ×2 if ComfyUI won't start.
- A few "had trouble installing" lines for an optional extra are usually harmless —
  only worry if ComfyUI later fails to start.

#### ⬇️ Step 2: Download Models
Downloads whatever links you put in the Settings cell. Already-downloaded files are
skipped. When it's done you'll see **✅ Step 2 finished**. Things to know:
- **Nothing entered?** It simply says no links were entered — that's fine.
- If some links fail you get a list at the end: *"⚠️ N item(s) did not finish"*.
  Fix those links and run the step again — finished files are skipped, and a download
  that was cut off is resumed.
- A **Civitai link** pasted into the wrong box is skipped with a hint — put Civitai
  links in the Civitai boxes (Step 2b) so they get the right file name.
- Text that isn't a web link is skipped with *"Not a web link"*.

#### ⬇️ Step 2b: Download from Civitai (optional)
Same idea, for the `civitai_*_links` boxes. You need a Civitai API key
(civitai.com → Account Settings → API Keys) saved as the **`CIVITAI_TOKEN` Secret**.
Skip it if you left those boxes empty.

#### 🚀 Step 3: Launch ComfyUI
Run it and wait. It keeps running — **that is normal**. After ComfyUI starts you'll
see your links:

```
✅ Cloudflare link:   https://xxxxx.trycloudflare.com
✅ Localtunnel link:  https://xxxxx.loca.lt
```

Open the **Cloudflare link** first. If it shows a DNS/connection error, use the same
tricks as in the Colab guide ([Cloudflare link not opening](#cloudflare-troubleshooting)),
or try the **Localtunnel link** (it shows a one-time "Tunnel Password" page — click
through it). If one of the tunnel tools can't start, you still get the others.
Keep the Kaggle tab open while you work.

It also prints where your images are going (see [Where everything is saved](#kg-folders)).

#### 💾 Save your add-ons (optional)
If you are **not** using `keep_between_sessions`, run this cell before you leave to
save your add-ons and workflows into two small `.tar` files. With
`keep_between_sessions: yes` this happens automatically whenever something changes.

#### 📦 Zip my images (near the bottom)
Run it any time to pack **all your images into one zip** — the easiest way to
download a whole batch.
1. Run the cell. It prints **✅ Done** and the zip's size.
2. In the right-hand panel open **Output → /kaggle/working** (click the refresh icon
   if the file isn't listed yet).
3. Find **`EasyComfyUI_images.zip`** → **⋮ → Download**.

Running it again replaces the zip with a fresh one. There is also a quick download link
under the message, but it doesn't work for everyone — the Output panel always does.

#### 🧹 Delete the zip (the very last cell)
The Output panel lets you **download** the zip, but not delete it. Once you have
downloaded it, free the space again in one of two ways:
- **Easiest:** run the **🧹 Delete the zip** cell. It removes only the zip — your images
  are not touched — and prints how much space it freed.
- **Or use the Console:** open Kaggle's **Console** and type this command:
  ```
  rm /kaggle/working/EasyComfyUI_images.zip
  ```

If you use Persistence this matters more, because `/kaggle/working` is kept for your
next session. You can zip again any time — just run the 📦 cell again.

#### ⏻ When you're done: stop the session
Closing the browser tab does **not** necessarily stop the session, and a running
session keeps using your weekly GPU quota. Kaggle's own tips page says an idle session
can stay alive for up to about an hour. Click the **⏻ power icon** in the toolbar (or
the session options) to stop it.

---

<a id="kg-keep"></a>
### 6️⃣ Keeping your stuff between sessions

Kaggle wipes the session when it ends. There are two ways to keep what matters:

**Option A — Kaggle Persistence (simplest, recommended)**
1. In the right-hand panel: **Notebook options → Persistence → Files only**.
   *Do this before your session ends — it can't save what is already gone.*
2. In the ⚙️ Settings cell write **`keep_between_sessions: yes`** and run it.
3. Work as usual. While ComfyUI runs, your add-ons, workflows and ComfyUI settings
   are saved automatically whenever they change (it checks every few minutes).
4. Next session: run Settings → Step 1 and they come back on their own. (Python
   packages aren't kept by Kaggle, so Step 1 re-installs what your add-ons need.)

**Option B — Manual**
Run the **Save** cell, download the two `.tar` files from `/kaggle/working/EasyComfyUI`,
upload them once as a **private Kaggle Dataset**, and attach that Dataset to the
notebook next time. Step 1 finds them automatically.

| | `keep_between_sessions: no` (default) | `keep_between_sessions: yes` + Persistence |
|---|---|---|
| Add-ons (custom nodes) | Lost unless you use the Save cell | ✅ Saved automatically |
| Workflows & ComfyUI settings | Lost unless you use the Save cell | ✅ Saved automatically |
| **Images** | In `/kaggle/working/EasyComfyUI/output` — download them | ❌ **Not kept** (temporary folder) — download them |
| **Models** | Downloaded again in Step 2 each session | Downloaded again in Step 2 each session |

Why aren't images kept in `yes` mode? Kaggle's saved folder is limited (about 20 GB, and
there is also a limit on how many files it can hold), so only the small, important
things are saved.
Use the **📦 Zip my images** cell (or ComfyUI's own download button) before you leave.

---

<a id="kg-folders"></a>
### 7️⃣ Where everything is saved

| Folder | What's in it |
|---|---|
| `/kaggle/temp/ComfyUI` | ComfyUI itself and your **models** — fast, but **wiped when the session ends** |
| `/kaggle/working/EasyComfyUI/` | Your save folder: `saved_custom_nodes.tar`, `saved_user_data.tar`, and (in `no` mode) the `output/` images folder |
| `/kaggle/temp/EasyComfyUI_output` | Images when `keep_between_sessions` is `yes` (temporary) |
| `/kaggle/working/EasyComfyUI_images.zip` | The zip made by the 📦 cell (delete it with the 🧹 cell when you're done) |

Only `/kaggle/working` shows up in the right-hand **Output** panel and is carried over
by Persistence. Models stay in the temporary folder on purpose — they are huge and
would quickly fill Kaggle's saved folder.

---

<a id="kg-rules"></a>
### ⚠️ Kaggle's rules & limits — please read

Kaggle is a free platform built for **data science and machine learning**. Its rules
apply to **your Kaggle account**, separately from this notebook's license, so please
read them yourself (they can change): **kaggle.com/terms** and **kaggle.com/aup**.

In plain words, as of when this guide was written:
- Kaggle's **Terms of Use** say the services are for your own **internal, personal,
  non-commercial use**, not for the benefit of third parties. If you plan to use your
  images commercially, check the terms first.
- Kaggle's **Acceptable Use Policy** lists "activity unrelated to ML data science"
  among the ways of abusing its resources. Running an image-generation interface can
  be seen as outside that, and Kaggle may restrict or close an account. Plenty of
  people run ComfyUI on Kaggle and several ComfyUI guides recommend it, but there is
  **no guarantee** — use it **at your own risk**, with your own account, and don't
  rely on that one account for anything important.
- **Limits** (approximate, they change): around **30 GPU hours per week** and about
  **12 hours per session**. When your weekly quota runs out, GPU sessions stop until
  it resets.
- **Never share a notebook with keys typed into it.** Use Secrets, and remove any
  keys before sharing or making a notebook public.

---

<a id="kg-trouble"></a>
### 🛠️ Troubleshooting on Kaggle

| What you see | What to do |
|---|---|
| **"Internet is OFF…"** | Settings → **Internet → On** (you may need to verify your phone). Then run Step 1 again. |
| **"No GPU found…"** | Settings → **Accelerator → GPU T4 ×2**, then run Step 1 again. |
| **P100 warning, or ComfyUI won't start on a P100** | Switch to **T4 ×2**. |
| **A cell has no ▶ button** | Select the cell, then use the toolbar **▶ Run** or **Shift + Enter**. |
| **Settings cell: "⚠️ Didn't understand this line"** | Check the line looks like `name: value`; the message suggests the right name if you made a typo. |
| **Step 2: "did not finish" list** | Those links failed — check they are direct download links, then run Step 2 again (finished files are skipped). |
| **"Civitai link skipped"** | Move that link to a Civitai box and use Step 2b. |
| **Out-of-memory error / ComfyUI crashes on a model** | Use a smaller or quantized (FP8 / GGUF) model, keep `gpu_memory_profile: Low VRAM`. For `CUDA out of memory`, you can also try `--disable-smart-memory` in `custom_args`. |
| **Cell stops by itself, or RAM runs out** | Try `custom_args: --cache-none`. See [Custom commands](#custom-commands). |
| **Link won't open (DNS error)** | See [Cloudflare link not opening](#cloudflare-troubleshooting), or use the Localtunnel link. Make sure Step 3 is still running. |
| **"Couldn't start the Cloudflare tunnel"** | The other links still work — use the Localtunnel link. |
| **Zip isn't in the Output panel** | Click the refresh icon in the Output panel; make sure the cell printed ✅ Done. |
| **I can't delete the zip in the Output panel** | That's expected — run the **🧹 Delete the zip** cell, or type `rm /kaggle/working/EasyComfyUI_images.zip` in the Console. |
| **My add-ons / workflows didn't come back** | Persistence must be **Files only** *before* the session ended; `keep_between_sessions` must be `yes`; run the Settings cell, then Step 1. Look in `/kaggle/working/EasyComfyUI` for `saved_custom_nodes.tar` / `saved_user_data.tar`. |
| **My images are gone** | In `keep_between_sessions: yes` mode images aren't kept — download them (or zip them) before the session ends. |
| **Session stopped / no GPU left** | Your weekly GPU quota may be used up — check it in your Kaggle account and try again after it resets. |
| **Something that worked suddenly fails after a Kaggle update** | Some ComfyUI-on-Kaggle guides suggest *Settings → Environment → Pin to original environment*. Try it, then run Step 1 again. |
| **Anything else** | Scroll up in the Step 3 output to the first red `[ERROR]` / `Traceback` line — it usually shows the real cause — and send it to support. |

---

<a id="kg-faq"></a>
### ❓ Kaggle FAQ

**Do I need Google Drive on Kaggle?**
No. The Kaggle version doesn't use Google Drive at all.

**Can I use the Colab notebook on Kaggle (or the other way round)?**
No — use the Kaggle file on Kaggle and the Colab file on Colab.

**Why "T4 ×2" if ComfyUI only uses one GPU?**
It's just the option Kaggle offers: two separate 16 GB GPUs. ComfyUI runs on the first
one, which is plenty for the recommended setup.

**How long can I run it?**
Roughly up to 12 hours per session and about 30 GPU hours per week. Both numbers are
set by Kaggle and can change.

**Can I use any model?**
Yes, anything ComfyUI supports — as long as it fits in one T4's 16 GB of memory.
Same advice as the Colab guide: choose smaller or FP8 / GGUF versions if needed.

**Are my keys safe?**
Save them as Kaggle **Secrets**. If you ever type a key into the Settings cell, remove
it before sharing the notebook.

**How do I delete the zip after downloading it?**
Run the **🧹 Delete the zip** cell, or type `rm /kaggle/working/EasyComfyUI_images.zip` in
Kaggle's Console. (The Output panel only offers *Download*.)

**Is it OK to use for commercial work?**
That depends on Kaggle's terms for your account — see
[Kaggle's rules & limits](#kg-rules) and check them yourself.

---

## 📚 Prompting Tips for FLUX Models

Black Forest Labs (the creators of FLUX) publish an official prompting
guide covering prompt structure, lighting, typography, model selection,
and more:

👉 [black-forest-labs/skills](https://github.com/black-forest-labs/skills)

A few quick rules from their guide worth remembering:
- FLUX does **not** support negative prompts — describe what you *want*
  instead of what you don't want.
- Natural, descriptive sentences work better than short keyword lists.
- Mentioning lighting explicitly (e.g. "soft golden-hour lighting") has one
  of the biggest impacts on output quality.
- To render text in an image, put it in quotes, e.g. `a sign that reads "OPEN"`.

---

## ❓ Frequently Asked Questions

**Q: My generated images — where do they go?**
A: **On Colab:** straight to your Google Drive, in a folder called `EasyComfyUI/output`.
They are not deleted when your Colab session ends. **On Kaggle:** see
[Where everything is saved](#kg-folders) in the Kaggle guide.

**Q: I closed the tab without running Step 4 — did I lose my custom nodes?**
A: Yes, anything installed that session that wasn't backed up via Step 4
will need to be reinstalled next time. Models you downloaded in Step 2 are
safe either way (they live in Drive-independent local storage that's
re-downloaded, or already skipped if present).

**Q: Can I use this on Colab's free tier?**
A: Yes — the default "Low VRAM" profile is designed for the free-tier T4
GPU.

**Q: Something else broke — what do I do?**
A: Scroll up through the Step 3 logs for the first red `[ERROR]` or
`Traceback` line — that usually points to the real cause. Feel free to
reach out for support.

---

## 📄 License

This notebook is provided for personal and commercial use as licensed to
you at the time of purchase/download. Please do not redistribute the
notebook file itself without permission.

This license covers the notebook only. Google Colab and Kaggle each have their
own terms of use for your account there — please read them (for Kaggle, see
[Kaggle's rules & limits](#kg-rules)).

---

Made with ❤️ — thank you for your purchase! If you'd like to support future updates, consider [buying a coffee](https://www.buymeacoffee.com/fawzan) ☕
