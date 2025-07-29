# Seed Plan + Deterministic Toggle

## Overview
This project implements the **"Seed plan + Deterministic toggle"** feature from the ComfyUI open-source coding challenge.  
It allows users to:
- Input a list of seeds (comma or space-separated).
- Deduplicate and store seeds in the run configuration.
- Enable a **Deterministic mode** to reproduce identical outputs with the same configuration.
- Generate a **stable image hash** for replaying identical results.

---

## Features
- **Seed Parsing:** Automatically splits and removes duplicate seed values.
- **Deterministic Toggle:** Ensures reproducible outputs when enabled.
- **Stable Hash:** Produces the same hash for the same seed configuration.
- **Serialization:** Exports the run configuration as `config.json` (or JSON string).
- **Unit Tests:** Verifies parsing, toggling, and hash stability.

---

## Files
- `seed_plan.py` – Core implementation.
- `test_seed_plan.py` – Unit tests (using `unittest`).
- `SeedPlan.ipynb` – Google Colab notebook with interactive widgets.

---

## How to Run
### 1. Run Directly
```bash
python seed_plan.py

** Example Output**

Seeds: [42, 43, 100]
Deterministic: True
Serialized Config:
 {
   "seeds": [42, 43, 100],
   "deterministic": true
 }
Image Hash (Stable): 3eebf1e7f3d97301

**Why This Feature?**
This feature is essential in AI image generation pipelines (ComfyUI, Stable Diffusion) because:

It ensures reproducibility – the same seed + settings = same image.

It enables controlled experimentation and versioning.

It helps with batch generation using a set of seeds.

