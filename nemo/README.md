# Nemo — OMEGA Lab project page

Project page for **Nemo** (formerly FacadeFixer; Chinese name 霓眸 as on the film's title card —
please confirm), a building health-check agent for Hong Kong: describe a building and a problem
in one sentence, and Nemo finds the building, reads its inspection history, plans and rehearses a
drone route on a 3D model, and brings the evidence together in a report. The page is written for
general visitors and leaves out model design, training and metrics.

- Page: <https://omega-hkustgz.github.io/projects/nemo/> (live once the lab site lists it)

## Working on the page

The page is `index.html` plus `assets/`; there is no build step. Rules for agents are in
[`AGENTS.md`](../AGENTS.md).

```sh
node tools/check.mjs     # what CI runs
node tools/serve.mjs     # look at it locally
```

## Sources

Everything on the page comes from material the team can show in public. Keep this list current.

| On the page | Source |
| --- | --- |
| Text | Written from what the current Nemo demo and the promotional film show. The limits follow the Nemo repository README. To be confirmed by the two project leads. |
| Hero console (SVG drawn by `assets/js/nemo-page.js`) | Made for this page: it explains Nemo's flow (sentence → history → route → rehearsal → report) and shows no result. The building, route and three defects are illustrative. Add `?nm-t=<ms>` to the page address to freeze it at a moment. |
| Team, affiliations | Given by the team. |
| Paper link | arXiv:2603.20148. |
| BibTeX | Four entries as arXiv exports them: 2603.20148, 2603.20143 (withdrawn on arXiv in May 2026; kept at the team's request), 2507.06564 (SkyVLN, as an IROS 2025 paper: accepted by IROS 2025 per its arXiv page) and 2605.21131 (UniT). |
| Award & news text | The three reports linked in the section: 广州市发展和改革委员会 (WeChat, 22 Sep and 1 Dec 2026) and 广州台 花城+ (29 Nov 2026). The award citation is the line on the award screen (photo `award-ceremony.jpg`); the English is our translation. |
| `award-*.jpg` | Photos from the team, December 2026: cropped to 3:2 (the team photo around the people and flag), resized to 1500 × 1000 and stripped of metadata. Photographer and permission: to fill in. |

### Adding a news report

Add an `<li>` at the top of `<ul class="nemo-news">` in `index.html`: the headline as a link in
its own language (`lang="zh"` for Chinese), then outlet · date · one line on what it reports.
Record it in the table above.
| `nemo-film.mp4`, `nemo-film-poster.jpg` | The team's promotional film (see below), re-encoded. Poster: frame at 0:04. |
| `case-*.mp4`, `case-*-poster.jpg` | Cut from the same film (see below). |
| `teaser.jpg` (link preview) | Frame at 1:35 of the film, cropped to 1200 × 630. |

### Videos

All clips come from one source file: the team's promotional film `1209(1).mp4` (3:41,
1920 × 1080, 9 Dec 2026), kept outside the repository. Chinese and English subtitles are burned
into the picture, so no separate caption file is needed. Re-encoded with ffmpeg (H.264, 1280 × 720,
two-pass, AAC 64 kb/s) to stay under 20 MiB per file and 50 MB per page.

| File | Cut from the film | Evidence label | What it shows |
| --- | --- | --- | --- |
| `nemo-film.mp4` (18.8 MB) | whole film | `real-world` | Introduction video: city footage and screen recordings of Nemo |
| `case-mirador.mp4` (14.4 MB) | 0:41–2:29 | `real-world` | Mirador Mansion, Tsim Sha Tsui: one sentence → building history → route → rehearsal → defects → report |
| `case-qifu.mp4` (4.8 MB) | 2:29–3:04 | `real-world` | 祈富楼, Hung Hom: route into the narrow gap between two towers |
| `case-photos.mp4` (3.6 MB) | 3:04–3:31 | `real-world` | A folder of site photos imported and turned into a report |

Film chapters on the page (seconds into `nemo-film.mp4`): 51, 91, 109, 127, 149, 184.

| Field | Value |
| --- | --- |
| Made by | To fill in |
| Photos and footage in the film | To fill in: where the city footage and the inspection photos come from, and who agreed to their public use |
| Credit | To fill in |

If the team makes dedicated case videos later, replace the three `case-*.mp4` files (same names)
and update this table.
