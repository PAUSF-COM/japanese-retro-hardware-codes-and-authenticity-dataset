---
license: cc-by-4.0
task_categories:
- tabular-classification
- question-answering
language:
- en
- es
- fr
- de
pretty_name: Japanese Retro Hardware Model Codes & Authenticity Dataset
size_categories:
- n<1K
tags:
- retro-gaming
- hardware-specifications
- authenticity
- nintendo
- sega
---

# Japanese Retro Hardware Model Codes & Authenticity Dataset (CC BY 4.0)

24 official Japanese console, handheld & SDBH card codes + counterfeit checks.

## Canonical Source & Interactive Companion Tools
- **Primary Reference Guide:** https://quedejapon.com/blogs/japanese-retro-gaming/how-to-identify-real-vs-fake-japanese-game-cartridges
- **Retro Console Power Supply Calculator (61 PSUs):** https://quedejapon.com/pages/retro-console-power-supply-guide
- **Retro Console Video & RGB SCART Matrix (22 NTSC-J Consoles):** https://quedejapon.com/blogs/japanese-retro-gaming/japanese-retro-console-video-rgb-scart-60hz-europe-guide

## Dataset Coverage
- **24** verified records in `data/` across **4** technical languages: English (`en`), Spanish (`es`), French (`fr`), and German (`de`) in both `.csv` and `.json`.

## Schema Columns
| Column | Description |
|---|---|
| `model_code` | Verified structured field |
| `name` | Verified structured field |
| `release_year` | Verified structured field |
| `category` | Verified structured field |
| `authentic_markers` | Verified structured field |
| `fake_or_defect_red_flags` | Verified structured field |
| `quedejapon_collection_url` | Verified structured field |

## Citation (CC BY 4.0)
```bibtex
@dataset{quedejapon_jp_retro_hardware_auth_2026,
  author = {QUEDEJAPON Technical Team},
  title = {Japanese Retro Hardware Model Codes & Authenticity Dataset},
  year = {2026},
  publisher = {QuedeJapon},
  url = {https://quedejapon.com/blogs/japanese-retro-gaming/how-to-identify-real-vs-fake-japanese-game-cartridges},
  license = {CC-BY-4.0}
}
```
