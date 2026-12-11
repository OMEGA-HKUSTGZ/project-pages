# Nemo — OMEGA Lab project page

Nemo (formerly FacadeFixer) helps building inspectors review facade photos, rehearse a drone route on a 3D model and assemble a draft inspection report. The Mirador Mansion screen recording follows one request through to a report. The inspecting professional reviews the findings.

## Demo sources and credits

The original case edits and team photographs were supplied in [PR #3](https://github.com/OMEGA-HKUSTGZ/project-pages/pull/3). Source filenames and poster times come from the [authors’ original media notes](https://github.com/Whitneyyyyy/project-pages/blob/d99aac53fde77c86cb31c3bb8c6d30894553ecb0/nemo/README.md). The three web edits preserve the original duration, use 720p H.264 video with AAC audio, and have English WebVTT captions describing the on-screen actions.

| Page asset | Source | What the visitor sees |
| --- | --- | --- |
| `case-mirador.mp4` and poster | `美丽都大厦剪辑版.mp4`, poster at 8.4 s | 28 s of the Nemo interface. The inspector requests a seepage check, reviews the simulated route, then views findings and a draft report. |
| `case-photos.mp4` and poster | `上传照片生成报告剪辑版.mp4`, poster at 11.6 s | 13 s of the interface showing photo-folder selection, processing and the resulting report. The real-world label refers to the site photos. |
| `case-qifu.mp4` and poster | `祈富楼剪辑版.mp4`, poster at 15.5 s | 31 s of route planning and virtual flight in the narrow gap at Kei Fu Building. |
| `teaser.jpg` | Mirador Mansion recording at 11.7 s, cropped to 1200 × 630 | Social preview of the route. The original map attribution is visible in the image. |
| `award-*.jpg` | Team-submitted competition photos, December 2026 | Ceremony, team, pitch, live demo and certificates. The contributors describe these as photos taken by team members. |
| Hero animation | Project-page illustration in `assets/js/nemo-page.js` | The building, route and three example findings illustrate the sequence on screen. |

The [review thread](https://github.com/OMEGA-HKUSTGZ/project-pages/pull/3) is the record for the two project leads’ confirmation of the public text, recordings, visible map imagery, inspection photos and report excerpts, and the credit line for those materials. The original submission identifies the files but leaves the recording and footage credits open. Record the confirmed wording here before official publication. The original promotional film, `1209(1).mp4`, includes city footage and AI-generated scenes. It remains in the original submission pending confirmation of its sources, public-use permission and credits.

## Text, award and related research

- The names and affiliations follow the list supplied by the team. The English project name for the page is Nemo. The competition entry used FacadeFixer.
- The award and competition dates are drawn from the reports linked in the page and the [organiser’s account of the final](https://www.gdghg.com/xwzx/gxyw/content/post_124599.html).
- The top paper link is [DefectBench](https://arxiv.org/abs/2603.20148), a related benchmark. The related-work citations include [SkyVLN](https://arxiv.org/abs/2507.06564) and [UniT](https://arxiv.org/abs/2605.21131). The team requested retention of [arXiv:2603.20143](https://arxiv.org/abs/2603.20143). The page and its copyable citation identify the authors’ withdrawal on 4 May 2026.

## Review and publication

Run `node tools/check.mjs` and `node tools/serve.mjs` from the repository root. Review `/projects/nemo/` at desktop and phone widths. The cases have native controls, posters, and English captions for muted playback. The publication checklist and authors are in [issue #2](https://github.com/OMEGA-HKUSTGZ/project-pages/issues/2). Once confirmed, the lab site can register `nemo/` and link the English and Chinese project catalogue entries to `/projects/nemo/`.
