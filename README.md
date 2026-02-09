## ✅ `README.md`

````md
# Phi-3 Mini JSON Extraction Fine-Tuning (Unsloth + Colab) → GGUF → Ollama

Fine-tunes `unsloth/Phi-3-mini-4k-instruct-bnb-4bit` on a small JSON extraction dataset and exports a quantized **GGUF** model for local inference with **Ollama**.

## What this repo contains

- `Fine Tuning.ipynb` — Colab notebook for training + exporting GGUF
- `json_extraction_dataset_500.json` — training data (prompt → JSON output)
- `Modelfile` — Ollama model definition (points to your exported `.gguf` file)

> Dataset format example is: input prompt + expected structured JSON output. :contentReference[oaicite:1]{index=1}

---

## 1) Setup (Local) — for training/inference with Python

### Create venv
```bash
python -m venv .venv
source .venv/bin/activate   # Linux/Mac
# .venv\Scripts\activate    # Windows PowerShell
````

### Install requirements

```bash
pip install -r requirements.txt
```

> Note: Full training requires a CUDA GPU (Colab is recommended).

---

## 2) Training in Colab

Open `Fine Tuning.ipynb` in Colab and run all cells.

It will:

* install dependencies
* load dataset
* fine-tune with LoRA using Unsloth
* export GGUF with:

  * `model.save_pretrained_gguf("gguf_model", tokenizer, quantization_method="q4_k_m")`

After export, you should get a `.gguf` file inside `gguf_model/`.

---

## 3) Prepare files for Ollama

You need:

* `Modelfile`
* the exported GGUF file (example name: `unsloth.Q4_K_M.gguf`)

### Put both in the same folder (recommended)

Example layout:

```
.
├─ Modelfile
└─ unsloth.Q4_K_M.gguf
```

If your gguf file has a different name, either:

* rename it to match the `Modelfile`, OR
* edit the first line of `Modelfile` to the correct file name.

Your current `Modelfile` expects:

```txt
FROM ./unsloth.Q4_K_M.gguf
```

---

## 4) Install Ollama

### Linux

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

### Mac / Windows

Install from the Ollama website app installer.

Verify:

```bash
ollama -v
```

---

## 5) Create and run the model in Ollama

From the folder containing `Modelfile` + `.gguf`:

### Create the Ollama model

```bash
ollama create json-extractor -f Modelfile
```

### Run it

```bash
ollama run json-extractor
```

### Test prompt

Paste something like:

```text
Extract the product information:
<div class='product'><h2>iPad Air</h2><span class='price'>$1344</span><span class='category'>audio</span><span class='brand'>Dell</span></div>
```

---

## Notes / Troubleshooting

* If `ollama create` fails, confirm:

  * the `.gguf` path in `Modelfile` is correct
  * the `.gguf` file is fully downloaded (not 0 bytes)
* GitHub tip: do NOT push large `.gguf` files to normal GitHub (size limits). Use:

  * Git LFS, or
  * Hugging Face, or
  * Google Drive release link

---

## License

Use responsibly. Ensure your base model license and dataset permissions are respected.

````

---

## ✅ `requirements.txt`

```txt
# Core training/inference stack (as used in your Colab notebook)
unsloth
trl
peft
accelerate
bitsandbytes
transformers
datasets
torch

# Common utilities
numpy
tqdm
````

> If you install locally and get CUDA/PyTorch issues, the fix is usually installing the correct PyTorch build for your GPU from PyTorch’s official install command (because `pip install torch` may pull CPU-only on some systems).

---

## Ollama quick run (copy/paste)

```bash
# in the folder with Modelfile + your exported gguf
ollama create json-extractor -f Modelfile
ollama run json-extractor
```