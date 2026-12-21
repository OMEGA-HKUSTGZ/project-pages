# Nemo — OMEGA Lab project page

Nemo (formerly FacadeFixer) helps building inspectors review facade photos, rehearse a drone route on a 3D model and assemble a draft inspection report. The Mirador Mansion screen recording follows one request through to a report. The inspecting professional reviews the findings.

## Demo sources and credits

The original case edits and team photographs were supplied in [PR #3](https://github.com/OMEGA-HKUSTGZ/project-pages/pull/3). Source filenames and poster times come from the [authors’ original media notes](https://github.com/Whitneyyyyy/project-pages/blob/d99aac53fde77c86cb31c3bb8c6d30894553ecb0/nemo/README.md). The three web edits preserve the original duration, use 720p H.264 video with AAC audio, and have English WebVTT captions describing the on-screen actions.

| Page asset | Source | What the visitor sees |
| --- | --- | --- |
| `case-mirador.mp4` and poster | `美丽都大厦剪辑版.mp4`, poster at 8.4 s | 28 s of the Nemo interface. The inspector requests a seepage check, reviews the simulated route, then views findings and a draft report. |
| `case-photos.mp4` and poster | `上传照片生成报告剪辑版.mp4`, poster at 11.6 s | 13 s of the interface showing photo-folder selection, processing and the resulting report. The building address is masked wherever it appears. |
| `case-qifu.mp4` and poster | `祈富楼剪辑版.mp4`, poster at 15.5 s | 31 s of route planning and virtual flight in the narrow gap at Kei Fu Building. |
| `teaser.jpg` | Mirador Mansion recording at 11.7 s, cropped to 1200 × 630 | Social preview of the route. The original map attribution is visible in the image. |
| `award-*.jpg` | Competition photos taken by the Guangxin Cup organiser, December 2026; the team members shown agreed to their public use | Ceremony, team, pitch, live demo and certificates. |
| Hero animation | Project-page illustration in `assets/js/nemo-page.js` | The building, route and three example findings illustrate the sequence on screen. |

The [review thread](https://github.com/OMEGA-HKUSTGZ/project-pages/pull/3) is the record for the two project leads’ confirmation of the public text, recordings, visible map imagery, inspection photos and report excerpts, and the credit line for those materials. The table below records the confirmed credits. The original promotional film, `1209(1).mp4`, includes city footage and AI-generated scenes. It remains in the original submission pending confirmation of its sources, public-use permission and credits.

### Credits confirmed by the team

| Material | Source | Public | Credit shown on the page |
| --- | --- | --- | --- |
| Three screen recordings and their posters | Recorded and edited by Hui Zhong and Shaojie Mo from the Nemo interface | Yes | Screen recordings by Hui Zhong and Shaojie Mo |
| Map imagery and 3D building models in the recordings | Hong Kong Lands Department open data: 3D models from `data.map.gov.hk`, imagery from `hkmapservice.gov.hk` | Yes, under the Lands Department terms of use | © The Government of the Hong Kong SAR, Lands Department |
| Site inspection photos inside the recordings (panel thumbnails and report pages) | Provided by a partner | Not used | Replaced in every frame with the images listed below |
| Stand-in defect photos | [DefectBench `data_sample`](https://github.com/Whitneyyyyy/DefectBench/tree/main/data_sample), research use (see below) | Yes, as research material | Defect photos shown in the recordings: sample images from the DefectBench benchmark |
| `award-*.jpg` | Taken by the Guangxin Cup organiser | Yes, with the team members’ permission | Award photos: Guangxin Cup organiser |

The partner's photos appeared in the report pages of all three clips and in the side-panel thumbnail of `case-mirador.mp4` and `case-qifu.mp4`. Each frame was patched from the 1080p edits in commit d99aac5: the original photos were located frame by frame, including while the report scrolls, and covered with the images below. Detection boxes were redrawn on the "detection result" copies in the category colours. The public edits include the final address masks from 1b1ba24. They were encoded for web playback at 1280 × 720, 30 fps (H.264, CRF 24, slow preset, fast start) with the existing AAC tracks and WebVTT captions unchanged.

The table identifies each replacement image and notes where a category or box differs from the benchmark annotations.

| Where it appears | Category in the recording | DefectBench sample | Annotated defect used |
| --- | --- | --- | --- |
| `case-photos.mp4`, record 2.1.1 | 水渍 (water stain) | `04.png` | Leakage stain |
| `case-photos.mp4`, record 2.1.2 | 抹灰层退化 (plaster deterioration) | `01.png` | Peeling |
| `case-mirador.mp4`, record 2.1.2 | 抹灰层退化 | `47.jpg` | Spalling |
| `case-mirador.mp4`, record 2.1.3 | 抹灰层退化 ×3 | `07.png` | Spalling ×3 |
| `case-mirador.mp4`, side-panel thumbnail | 抹灰层退化 ×2 | `06.png` | Spalling ×2 |
| `case-qifu.mp4`, record 2.1.1 | 污染物 (contaminant) | `02.jpg` | Graffiti (External Fixings; the sample set has no surface-contaminant image) |
| `case-qifu.mp4`, side-panel thumbnail | 混凝土裂缝 / 植被生长 | `48.jpg` | Vegetation growth; the crack box marks the visible crack line, which is not annotated |

DefectBench is released for academic research. Its images come from public datasets that keep their own terms, listed in the benchmark's [DATASET.md](https://github.com/Whitneyyyyy/DefectBench/blob/main/DATASET.md).

In all three clips the photo coordinates (采集机位), capture times (采集时间), source image file names (来源影像) and the building cell of each record are mosaicked; the tracker follows each table row while the report scrolls. The reference-photo dates in the side panels are mosaicked too. In `case-mirador.mp4` the street address is mosaicked in the breadcrumb, the sidebar fields and the summary header. In `case-qifu.mp4` the street address and the capture dates on the building-information page are mosaicked. Each video on the page carries the note: "Demo footage. The defects shown are illustrative and do not represent the actual condition of the building. Defect images: DefectBench sample data", linked to the DefectBench `data_sample` folder.

In `case-photos.mp4` the street address and the photo coordinates are blurred in the chat prompt, the file dialog, the upload prompt, the import panel, the breadcrumb, the sidebar fields, the report title page, the summary and the record tables. `case-photos-poster.jpg` was taken again from the patched clip at 11.6 s.

## Text, award and related research

- The names and affiliations follow the list supplied by the team. The English project name for the page is Nemo. The competition entry used FacadeFixer.
- The award name follows the organiser’s announcement and the stage screen at the ceremony: 最佳单项奖 (Best Individual Award), in the 最具应用场景 (Best Application Scenario) category. The certificate photo shows the top-100 certificates from an earlier round, not the award certificate.
- The award and competition dates are drawn from the reports linked in the page and the [organiser’s account of the final](https://www.gdghg.com/xwzx/gxyw/content/post_124599.html).
- The top paper link is [DefectBench](https://arxiv.org/abs/2603.20148), a related benchmark. The related-work citations include [SkyVLN](https://arxiv.org/abs/2507.06564) and [UniT](https://arxiv.org/abs/2605.21131). The withdrawn FacadeFixer preprint (arXiv:2603.20143) is not cited on the page, at the team’s request.

## Review and publication

Run `node tools/check.mjs` and `node tools/serve.mjs` from the repository root. Review `/projects/nemo/` at desktop and phone widths. The cases have native controls, posters, and English captions for muted playback. The publication checklist and authors are in [issue #2](https://github.com/OMEGA-HKUSTGZ/project-pages/issues/2). Once confirmed, the lab site can register `nemo/` and link the English and Chinese project catalogue entries to `/projects/nemo/`.
