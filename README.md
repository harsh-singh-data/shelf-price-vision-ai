# Shelf-Price Vision AI

Vision AI that checks promo prices on 1,600 store shelf photos a day: OCR + vision-LLM cascade, 9-model benchmark, free-GPU fallback

> Case study. The work was done at Sundrop Brands; code and data belong to the company, so this repo covers the problem, the design and the results.

**Stack:** Python, OpenCV, RapidOCR, Gemini Flash / Flash-Lite, open vision models (Qwen-VL, Gemma 3) on Kaggle GPUs, OpenRouter, PostgreSQL, Linux cron

## The problem
Field merchandisers photograph promo shelves in large-format retail stores every day to prove the offer price is on the tag. Nobody could check tens of thousands of photos by hand, and the existing OCR pipeline could decide only **42%** of them. The photos are small (750x1000), tags are tiny, and the budget for AI calls was close to zero.

## How it works
```mermaid
flowchart LR
  A[Nightly pull<br/>1,600 shelf photos<br/>9 retail chains] --> B{Blank / covered<br/>frame check}
  B -->|blank| X[Flag to officer]
  B --> C[OCR funnel<br/>3x tag zoom<br/>yellow-tag finder]
  C -->|settled ~40%| R[Daily Excel<br/>per photo verdict]
  C -->|hard ones,<br/>hardest first| G[Gemini Flash<br/>97% on answer key]
  G -->|free cap hit| M[Free backup model<br/>94%]
  M -->|cap hit| K[Self-hosted open model<br/>Kaggle GPU<br/>takes all leftovers]
  G --> R
  M --> R
  K --> R
```

<!--AUTO-->
## Results
- Price-checked **27,700 promo photos** from **888 Reliance Smart stores** with a **9-stage OCR funnel**
- Lifted auto-passes **9,080 to 9,702** (**95.5%** agree with old pipeline, 4,780 of 5,003) via **3x price-tag zoom** and yellow-tag colour detection; scaled to **~6,000 photos/day** batches (OCR settles ~40%, rest queued to free vision AI)
- Built a **₹0 vision-AI reader** for promo shelf photos that falls back across **5 free models on 3 providers** (Gemini, Groq, OpenRouter; **8 Gemini keys**) and waits for each quota reset; on a **200-photo answer key** it read the shelf price right on **142 of 145** tags and got **97%** of price verdicts right; added a per-person **morning report** (906 photos/day in **14 s**) that also flags blank-frame uploads and re-used photos
- Flagged **354 likely non-compliant shelf tags** across **2 SKUs** by matching OCR prices to the promo offer list
- Switched the nightly promo check to the **December offer list (80 offers, 3 chains)** and hand-audited all **185 price alerts** from **1,525 Reliance photos**: confirmed **39 real above-offer breaches** and **52 wrong-product tags**, cleared **47 false alarms** and corrected the microwave offer (₹25 to 27) that would have wrongly flagged **28 stores**; repeated on the next **977-photo** night, hand-checking **all 977**: auto-OK was right on **368 of 369 (99.7%)** and shelf prices were read right on **656 of 703 (93%)**; review raised confirmed-OK photos **369 to 573**; extended the check from **1 to 4 retail chains** (**1,285 photos**, all hand-checked; **72 of 72** price breaches held on a zoomed re-check) and rewrote the decision rules, cutting undecided photos **169 to 72** and lifting alert precision from **32 of 48 to 25 of 25** on the same 977 photos; on the 3 new chains **75 of 75** auto-OKs were right; then checked a full week, **10,882 photos across 4 chains**, for a leadership file: **379 above-offer prices** confirmed, with a blind re-check of **300 random photos** agreeing on **97%**
- Traced unreadable tags to the field app saving every photo at **750x1000** (no hi-res copy exists), pointing to the fix: a **tag close-up photo** in the form
- Benchmarked **9 OCR / vision-LLM readers** on a **200-photo answer key**: Gemini **97%**, best open model **88%**, OCR **64%**, old pipeline **42%**; ran open models on a free **30 h/week Kaggle GPU** with per-model time caps
- Shipped a nightly job that checks **1,265+ store photos/day** end to end: pulls the day's forms, screens out blank frames (**5%**) at zero AI cost, settles clear tags with on-server **OCR (98% right on what it settles)**, sends the rest through a **cost-aware cascade** of free vision models, and pushes leftovers to an automated **2-GPU open-model batch (Qwen2.5-VL, ~5 GPU-min per 40 photos, hard time caps)**, delivering a one-day issues Excel on an admin web card with every download logged; added a **two-reader confirm rule** so every auto "OK" is trusted (wrong OKs **4 of 24 → 0** on a hand-checked sample; 334 of 1,159 photos cleared with no human look); then raised photo-reading accuracy on the hardest photos **85% to 93.5%** (200 fresh photos) at ₹0 by sending **10 photos per AI request** and telling the model which product to find, with **131 of 131** auto-OKs right
<!--/AUTO-->
