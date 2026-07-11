# ICU ICD-10 Coder (DCCM-Mode)

A single-file, offline, browser-only tool for adult critical care. It matches pasted
clinical free-text to **ICD-10-CM** codes with negation handling, produces an
**educational SOI/ROM acuity estimate**, and — new — can generate a **draft clinical
summary using a local AI model that runs entirely in your browser**.

**Live:** https://kna85.github.io/DCCM-Mode/

> ⚠️ **Coding and documentation aid — not a source of truth.** Every output must be
> validated by a clinician against the institution's current ICD-10-CM/AM master and the
> original note before any clinical, billing, or benchmarking use. Do not enter patient
> identifiers (name, MRN, DOB) or other PHI.

---

## What it does

The tool has three tabs.

**1. Coder.** Paste the patient's history, senior review, and any extra notes into three
panes. It returns weighted ICD-10-CM suggestions with clause-level **negation handling**
(e.g. "no GI bleed" is held back, not coded), clinician **shorthand expansion** (AKI, CRRT,
DKA, NSTEMI, and many more), a confidence bar per code, and copy / CSV export. It also
shows an **illustrative Severity of Illness (SOI) / Risk of Mortality (ROM)** estimate and
an illustrative predicted in-hospital mortality band.

> The SOI/ROM figure is an **educational heuristic** derived from the selected codes. It is
> **NOT** the validated 3M APR-DRG SOI/ROM, is **NOT** case-mix adjusted, and must not be
> used for clinical decisions, prognostication, benchmarking, or billing.

**2. Reference list.** The full curated code set, searchable by code or diagnosis and
filterable by specialty group, with one-click copy.

**3. AI Summary.** Generates a 3–4 sentence draft summary of a pasted note using a small
language model that runs **on your device via WebGPU** — no server, no external API. See
the section below for details and limits.

---

## Privacy model

- **Coder and Reference** run 100% offline in the browser. No network calls, no data leaves
  the machine.
- **AI Summary** processes the pasted text **locally in the browser**. The clinical text is
  never sent to any server or third-party API. The only network activity is a **one-time
  download of the model weights** (~1–2 GB) from a public CDN on first use; the weights are
  then cached for offline use. The model weights are generic — they contain no patient data.
- The hosted page itself is static (GitHub Pages), so nothing you type is transmitted to the
  host either.

Because of this design, the tool can also be served from a hospital intranet or a shared
drive with no backend.

---

## AI Summary — requirements & notes

- **Browser:** latest desktop **Chrome** or **Edge** (WebGPU required). If WebGPU is
  unavailable the AI tab shows a notice; the Coder and Reference tabs still work everywhere.
- **First load:** click **Load model** once. The model downloads (~1–2 GB) and is cached; it
  loads much faster afterward and works offline.
- **Models:** Llama 3.2 3B (default, balanced), Llama 3.2 1B (fastest/smallest), or Qwen 2.5
  3B. If the default GPU-optimized build is unsupported on your hardware, the tool
  automatically retries a more compatible build.
- **Powered by** [WebLLM](https://github.com/mlc-ai/web-llm) (MLC AI), loaded from CDN.

> AI summaries are **drafts only**. A local model can miss or invent findings. A clinician
> must verify every summary against the original note before any use.

---

## Running it

### Use it online
Just open the live URL above in Chrome or Edge.

### Run it locally
Because WebLLM caches best over HTTP (not `file://`), serve the folder rather than
double-clicking the file:

```bash
# from the folder containing index.html
python3 -m http.server 8000        # Windows: python -m http.server 8000
```

Then open **http://localhost:8000** in Chrome or Edge. The Coder and Reference tabs also work
fine opened directly as a file.

### Offline / intranet use
Serve `index.html` from any static web server or a shared drive. The Coder and Reference
tabs need no internet at all; the AI tab needs internet only for its one-time model download
(after which it is cached).

---

## Deployment (GitHub Pages)

This repo is the source of truth for the live tool.

1. Push the updated `index.html` to the **repository root**.
2. Keep the empty **`_nojekyll`** file in the root so GitHub Pages does not run Jekyll.
3. GitHub Pages redeploys automatically; every device sees the new version at the same URL
   within a minute or two.

---

## Editing the tool

Everything lives in **`index.html`** — no build step, no dependencies for the coder itself.

- **Add / edit codes:** the `SEED` array. Each row is
  `["CODE", "Description", "Specialty · Group"]`. Keep that exact shape and grouping
  convention.
- **Add shorthand:** the `SYN` map, mapping an abbreviation to the canonical term used in a
  description (e.g. `"crrt": "renal dialysis"`).
- **Negation** is handled clause-by-clause by the matcher — preserve this behaviour when
  editing (negated mentions must stay held back).
- Keep it a **single self-contained `index.html`**. Do not add a backend, external script, or
  network call to the coder — the "no PHI leaves the machine" guarantee depends on it. (The
  AI tab's WebLLM import and one-time model download from CDN is the only intentional
  exception, and it still processes text locally.)

---

## Status / roadmap

- ✅ ICD-10-CM coder with negation + shorthand
- ✅ Educational SOI/ROM acuity estimate
- ✅ Reference list
- ✅ On-device AI draft summary (WebLLM)
- ⏳ Pilot with colleagues on **synthetic / de-identified notes**, then evaluate for
  hospital-hosted deployment

---

## Disclaimer

This software is provided for documentation support and educational purposes only. It does
not provide medical advice and is not a substitute for professional clinical judgement. All
codes, acuity estimates, and AI-generated summaries must be independently verified before any
clinical, coding, billing, or benchmarking use. Do not enter PHI.
