# BIM Change Detection Report
_Generated 2026-07-08 00:11_

- **Run tag:** `design3__as_built3__20260708_001110`
- **Design (IFC):** `design3.ifc`
- **As-built (E57):** `as_built3.e57`
- **Training this run:** no (existing model)
- **Grouped by IFC category:** yes


## Alignment
- Overlap quality: **92.0%** of as-built within 10 cm
- Local-shift offset: `[-3.94264570e+04  1.59848078e+05  1.38725052e+02]`

## Change-label distribution (ground truth)
| class | points | share |
|---|---|---|
| unchanged | 832,129 | 86.9% |
| addition | 56,493 | 5.9% |
| deletion | 0 | 0.0% |
| deviation | 69,382 | 7.2% |
| deletion | 2,171,365 | 33.7% |

## Inference metrics
- **mIoU = 0.1442**, coverage 5,325,726/7,401,944

| class | IoU | Acc |
|---|---|---|
| unchanged | 0.631 | 0.920 |
| addition | 0.392 | 0.550 |
| deletion | 0.000 | 0.000 |
| deviation | 0.114 | 0.773 |

> Change-head deletion IoU is 0 by design; deletion in the full map is geometric.

## Predicted change map (model + geometric deletion)
| class | points | share |
|---|---|---|
| unchanged | 4,945,961 | 66.8% |
| addition | 37,585 | 0.5% |
| deletion | 2,171,365 | 29.3% |
| deviation | 247,033 | 3.3% |

## IFC category aggregation
- Addition attribution tolerance: **20 cm** (nearest design element; beyond → *uncategorized*)
- As-built points attributed to an element: **882,858/958,004**
- Addition points: 37,585 total — 16,146 attributed, **21,439 uncategorized**
- Full per-category report: `/home/bim/bim_change_detection/ME-CPT/exp/runs/design3__as_built3__20260708_001110/report_by_ifc_20260708_0048.md` (also in the Results tab → 'By IFC category')
- Element CSV: `/home/bim/bim_change_detection/ME-CPT/exp/runs/design3__as_built3__20260708_001110/elements_by_ifc_20260708_0048.csv`
- CloudCompare PLY with scalar fields (`pred_class` / `element_idx` / `category_id`): `/home/bim/bim_change_detection/ME-CPT/exp/runs/design3__as_built3__20260708_001110/change_by_ifc_20260708_0048.ply`

## Outputs
- `/home/bim/bim_change_detection/ME-CPT/exp/runs/design3__as_built3__20260708_001110/design3__as_built3__20260708_001110_gt.ply`
- `/home/bim/bim_change_detection/ME-CPT/exp/runs/design3__as_built3__20260708_001110/design3__as_built3__20260708_001110_predicted.ply`
- `/home/bim/bim_change_detection/ME-CPT/exp/runs/design3__as_built3__20260708_001110/design3__as_built3__20260708_001110_full.ply` (all 4 classes)
- pair: `/home/bim/bim_change_detection/ME-CPT/data/mecpt_pairs/pairs/design3__as_built3__20260708_001110.npz`   aligned: `/home/bim/bim_change_detection/ME-CPT/data/mecpt_pairs/aligned__design3__as_built3__20260708_001110.npz`
- `/home/bim/bim_change_detection/ME-CPT/exp/runs/design3__as_built3__20260708_001110/change_by_ifc_20260708_0048.ply` (by IFC category — scalar fields)
- element side-car: `/home/bim/bim_change_detection/ME-CPT/data/mecpt_pairs/pairs/design3__as_built3__20260708_001110_elements.npz`   elements: `/home/bim/bim_change_detection/ME-CPT/data/mecpt_pairs/elements__design3__as_built3__20260708_001110.json`

Legend: grey = unchanged · blue = addition · red = deletion · yellow = deviation · magenta = uncategorized addition.
