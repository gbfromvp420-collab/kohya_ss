# Getting started: set up and run Kohya's GUI

This is the short path from a fresh machine to a running GUI and a first LoRA training job. Detailed install flags, cloud providers, and advanced options live in the linked docs — start here, then open those only if you need them.

## What this program is

Kohya's GUI is a browser form that builds and launches [kohya-ss/sd-scripts](https://github.com/kohya-ss/sd-scripts) training commands. You fill in paths and training settings; the GUI writes the command line and starts training.

It does **not** generate images by itself. After training you load the resulting LoRA / checkpoint in an image generator such as Automatic1111, ComfyUI, or Forge.

Typical first use: train a **LoRA** of a person, character, or style on a local NVIDIA GPU.

## What you need

| You need | Why |
|----------|-----|
| **NVIDIA GPU** with CUDA | Required for local training. VRAM needs vary; 8 GB can do a small SD 1.5 LoRA, 12 GB+ is more comfortable for SDXL. |
| **Python 3.10 or 3.11** (not 3.12+) | Pinned in `pyproject.toml` as `>=3.10,<3.12`. The `uv` launcher uses the version in `.python-version` (currently `3.11`). |
| **Git** | Clone this repo **and** the `sd-scripts` submodule. Always clone with `--recursive`. |
| **CUDA Toolkit 12.8** | Needed for the PyTorch CUDA wheels this project expects. |
| **Disk space** | Several GB for Python packages, plus space for your base model, dataset, and outputs. |

No local GPU? Skip the local install and use [Colab](https://github.com/camenduru/kohya_ss-colab), [Runpod](installation_runpod.md), or [Novita](installation_novita.md).

macOS: use the [pip Linux/macOS guide](Installation/pip_linux.md). CUDA does not apply to Apple Silicon.

## 1. Install and start the GUI

Pick **one** method. `uv` is the recommended local path: one script clones the environment and starts the UI.

### Windows (`uv`, recommended)

1. Install [Python 3.11.9](https://www.python.org/ftp/python/3.11.9/python-3.11.9-amd64.exe) and enable **Add to PATH**.
2. Install [Git for Windows](https://git-scm.com/download/win).
3. Install [CUDA Toolkit 12.8](https://developer.nvidia.com/cuda-12-8-0-download-archive?target_os=Windows&target_arch=x86_64).
4. In a terminal:

```cmd
git clone --recursive https://github.com/bmaltais/kohya_ss.git
cd kohya_ss
.\gui-uv.bat
```

If `uv` is missing, the script offers to install it (`Y`). The first launch downloads PyTorch and other packages and can take several minutes.

### Linux (`uv`, recommended)

```bash
sudo apt update
sudo apt install python3.11 python3.11-tk python3.11-venv git
```

Install [CUDA Toolkit 12.8](https://developer.nvidia.com/cuda-12-8-0-download-archive?target_os=Linux&target_arch=x86_64) for your distro, then:

```bash
git clone --recursive https://github.com/bmaltais/kohya_ss.git
cd kohya_ss
./gui-uv.sh
```

### If `uv` is not a good fit

Use the older pip + `setup` / `gui` scripts:

| Platform | Install | Start |
|----------|---------|-------|
| Windows | [pip_windows.md](Installation/pip_windows.md) → `setup.bat` | `gui.bat` |
| Linux / macOS | [pip_linux.md](Installation/pip_linux.md) → `./setup.sh` | `./gui.sh` |

On Windows, `setup.bat` opens a numbered menu. Type **`1`** and press Enter to install. Wait until it finishes (several minutes). Then type **`6`** to open the GUI, or close the menu (`7`) and run `gui.bat` yourself. Skip options 2–5 unless you have a specific reason. Do not mix this `venv` install with `gui-uv.bat` (that uses a separate `.venv`).

### Cloud / Docker

| Option | Guide |
|--------|-------|
| Browser only (no local GPU) | [Colab notebook](https://github.com/camenduru/kohya_ss-colab) (community-maintained) |
| Runpod | [installation_runpod.md](installation_runpod.md) |
| Novita | [installation_novita.md](installation_novita.md) |
| Docker | [installation_docker.md](installation_docker.md) |

### When it is running

The terminal prints a local URL, usually `http://127.0.0.1:7860`. Open that in a browser.

Useful flags (same on `gui-uv.bat`, `gui-uv.sh`, `gui.bat`, `gui.sh`):

```text
--inbrowser          Open the UI in your default browser
--listen 127.0.0.1   Bind address (use 0.0.0.0 to reach it from another machine)
--server_port 7860   Port
--share              Gradio public share link
--headless           Required on SSH / Runpod / Docker: no local file-picker dialogs
```

Example (local Windows):

```cmd
.\gui-uv.bat --listen 127.0.0.1 --server_port 7860 --inbrowser
```

Example (remote Linux over SSH):

```bash
./gui-uv.sh --headless --listen 0.0.0.0 --server_port 7860
```

Always pass `--headless` on a machine with no desktop. Without it, a file-overwrite dialog can freeze training with nothing shown in the browser.

`--recursive` on `git clone` is required. A zip download or a clone without submodules leaves `sd-scripts/` empty, the GUI may still open, and training then fails because `sdxl_train_network.py` (and the other trainers) are missing.

## 2. What the tabs are for

| Tab | Use it when |
|-----|-------------|
| **LoRA** | First training job for most people. Small add-on file, not a full model. |
| **Dreambooth** | Full-model subject training. Heavier VRAM and disk use. |
| **Finetuning** | Continue training a full checkpoint. |
| **Textual Inversion** | Train an embedding (a new token), not a LoRA. |
| **LECO / Anima LLLite** | Specialized workflows. Ignore until you need them. |
| **Utilities** | Caption images, prepare Dreambooth/LoRA folders, merge or resize LoRAs. |
| **Settings** | GUI defaults. Optional `config.toml` path defaults are described in the [README](../README.md#custom-path-defaults-with-configtoml). |
| **About** | Version and in-app README. |

Stay on **LoRA → Training** for the first run.

## 3. Prepare a dataset

The LoRA tab's **Image folder** must be the **parent** of one or more concept folders. Each concept folder is named:

```text
<repeats>_<name>
```

The image files keep their current names. Only the **folder** uses the `<repeats>_<name>` pattern. Do not rename `pcc_person1.png` to `10_pcc_person.png`.

Example if you already have `pcc_person1.png` + `pcc_person1.txt`:

```text
C:/ai/datasets/my_lora/          ← set LoRA "Image folder" to this parent
└── 10_pcc_person/               ← create this folder (10 repeats, concept pcc_person)
    ├── pcc_person1.png          ← image stays named as-is
    ├── pcc_person1.txt          ← caption must share the image basename
    ├── pcc_person2.png
    └── pcc_person2.txt
```

- `10` is how many times each image is repeated per epoch. `pcc_person` is the concept name (often your trigger word).
- Point **Image folder** at `C:/ai/datasets/my_lora`, **not** at `10_pcc_person`.
- Pair each image with a `.txt` (or `.caption`) file of the same basename (`pcc_person1.png` + `pcc_person1.txt`). The caption text is what the trainer learns; if a caption file is missing, the folder name is used instead.
- One pair is enough to test the layout. For a real LoRA, 10–30 well-cropped images works better than a huge uncaptioned dump.

Optional: **Utilities → Dreambooth/LoRA Folder preparation** copies a loose image folder into this layout. Details: [image_folder_structure.md](image_folder_structure.md).

## 4. Fill in the LoRA tab and start training

Open **LoRA → Training**. You only need these fields for a first run.

### Source model

1. **Pretrained model name or path** — a local `.safetensors` / `.ckpt`, or a Hugging Face id such as `stabilityai/stable-diffusion-xl-base-1.0`.
2. Tick the checkbox that matches that model: **SDXL**, **SD3**, **Flux.1**, and so on. Leave them unchecked for SD 1.5.
3. **Trained Model output name** — filename stem, for example `my_character_lora` (no extension).
4. **Image folder** — the parent folder from step 3 (`.../my_lora`, not `.../10_pcc_person`).

### Folders

1. **Output directory for trained model** — where the `.safetensors` LoRA will be written.
2. **Logging directory** — optional; set it if you want TensorBoard logs.
3. **Regularisation directory** — leave empty for a first run.

### Parameters → Basic

Defaults are usable. Common first-run values:

| Field | Typical first try |
|-------|-------------------|
| LoRA type | `Standard` |
| Train batch size | `1` |
| Epoch | `10` (raise later if it underfits) |
| Learning rate | leave default, or `1e-4` for many SD 1.5 LoRAs |
| Max resolution | `512,512` for SD 1.5; `1024,1024` for SDXL |
| Network Rank (Dimension) | `16` or `32` |
| Network Alpha | same as rank, or half of rank |

SDXL: also see [LoRA/top_level.md](LoRA/top_level.md) (12 GB+ VRAM, train U-Net only is recommended).

### Start

Click **Start training**. Progress prints in the same terminal that launched the GUI. When it finishes, look in the output directory for `<output_name>.safetensors` (and epoch checkpoints if you enabled saving every N epochs).

Load that file as a LoRA in your image generator and include the trigger / caption tokens in the prompt.

## 5. If something goes wrong

| Symptom | What to check |
|---------|----------------|
| `No module named 'gradio'` / setup never finished | You started `gui.bat` / `gui.sh` without a successful install. Use `gui-uv.*` (it installs on first run) or run `setup.bat` / `./setup.sh` first. |
| `No module named 'tkinter'` | Install the OS tk package (`python3.11-tk` on Ubuntu) or reinstall Python with tcl/tk enabled. |
| `sd-scripts` files missing / `can't open file ... train_network.py` | Re-clone with `--recursive`, or run `git submodule update --init --recursive` in the repo root. Do not use a GitHub zip download. |
| Python version rejected | Use 3.10 or 3.11 only. Uninstall extra 3.12+ copies from PATH, or use `setup-3.10.bat` on Windows if several Pythons are installed. |
| GUI opens, training never starts over SSH | Restart with `--headless`. |
| Image-folder verification fails | Point **Image folder** at the parent of `10_name` folders, not at the folder that contains the jpg files. |
| Out of GPU memory | Batch size `1`, enable gradient checkpointing, lower resolution, or use an 8-bit optimizer in Parameters. |
| Upgrade after `git pull` | `uv` users: just run `gui-uv` again. pip users: rerun `setup.bat` / `./setup.sh`. |

More install detail: [uv on Windows](Installation/uv_windows.md), [uv on Linux](Installation/uv_linux.md), [pip on Windows](Installation/pip_windows.md), [pip on Linux/macOS](Installation/pip_linux.md).

## Next

- Default folders on every launch: copy `config example.toml` to `config.toml` (see the [README](../README.md#custom-path-defaults-with-configtoml)).
- LoRA knobs: [LoRA/options.md](LoRA/options.md).
- Sample images during training: [README](../README.md#sample-image-generation-during-training).
