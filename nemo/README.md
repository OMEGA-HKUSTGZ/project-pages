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
| `case-*.mp4`, `case-*-poster.jpg` | Three individual demo edits. Each poster is a frame from its corresponding clip. |
| `teaser.jpg` (link preview) | Frame at 1:35 of the film, cropped to 1200 × 630. |

### Videos

The main film comes from the team's `1209(1).mp4` (3:41, 1920 × 1080, 9 Dec 2026).
The web version uses H.264 at 1280 × 720 with AAC audio and embedded Chinese and English subtitles.

The three case videos use the separate edits listed below. All retain their full duration,
1920 × 1080 resolution, 30 fps and original AAC streams. The first two use two-pass H.264
encoding. The third uses the original H.264 stream. Each MP4 is optimized for progressive playback.

| File | Source and poster time | Evidence label | What it shows |
| --- | --- | --- | --- |
| `nemo-film.mp4` (18.8 MB) | whole film | `real-world` | Introduction video: city footage and screen recordings of Nemo |
| `case-mirador.mp4` (13.3 MB) | `美丽都大厦剪辑版.mp4`, 8.4 s | `real-world` | Mirador Mansion, Tsim Sha Tsui: one sentence → building history → route → rehearsal → defects → report |
| `case-qifu.mp4` (11.4 MB) | `祈富楼剪辑版.mp4`, 15.5 s | `real-world` | Ki Fu Building (祈富楼), Hung Hom: route into the narrow gap between two towers |
| `case-photos.mp4` (3.5 MB) | `上传照片生成报告剪辑版.mp4`, 11.6 s | `real-world` | A folder of site photos imported and turned into a report |

Film chapters on the page (seconds into `nemo-film.mp4`): 53, 91, 109, 128, 149, 184.

| Field | Value |
| --- | --- |
| Made by | To fill in |
| Photos and footage in the film | To fill in: where the city footage and the inspection photos come from, and who agreed to their public use |
| Credit | To fill in |

When replacing a case video, keep the filename, refresh its poster and update the table above.
