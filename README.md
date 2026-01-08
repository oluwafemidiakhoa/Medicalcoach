# MedLabel Coach 💊 — continuous, open-source, label-grounded medication answers

**What it is:** an LLM + retrieval system that answers medication questions using **only official label evidence** (starting with FDA labels via openFDA).  
> ⚠️ Educational only — not medical advice.

## Continuous (without burning GPU)
Freshness comes from **data refresh + eval gates**, not constant training:
1) Refresh label shards on a schedule (daily/weekly)
2) Build a small training dataset snapshot (JSONL)
3) Run an evaluation gate (schema + basic faithfulness checks)
4) Optionally train/push a new PEFT adapter only when it improves

## Real-world UX features (people actually use)
- ✅ Cite label sections used
- ⚠️ Warning banner + “not medical advice”
- 📄 Export as PDF / shareable
- 🔗 Share link (prefills drug + question)
- 🧑‍⚕️ Questions to ask your pharmacist (label-grounded)

## Recommended Hugging Face repos (under https://huggingface.co/mgbam)
- Dataset: `mgbam/medlabel-coach-labels`
- Adapter: `mgbam/medlabel-coach-adapter`
- Space app: `mgbam/medlabel-coach`

## Contributing
See `CONTRIBUTING.md` and `SECURITY.md`.
"# Medicalcoach" 
