# 0x03. HTML Module Project: Visit Sigimo (Semantic & Accessible Multi-Page Website)

## Topic
Visit Sigimo — Birthplace of Bilille & Jimma Zone Travel Guide, a four-page travel website about Sigimo woreda in the western highlands of Jimma Zone, Oromia, Ethiopia.

## Description of Each Page
- website/index.html: Home page introducing Sigimo as the birthplace of Bilille (Mahbuba), top nature and heritage highlights, a nested list of local experiences, a three-step bus/minibus trip planner from Jimma, and an external tourism link.
- website/about.html: Articles about Bilille (Mahbuba) of Sigimo (with her historical portrait), protecting the Sigmo-Geba State Forest, and local honey and coffee farming, plus weather details and a quick-facts aside.
- website/schedule.html: Accessible weekly tour timetable, captioned Bilille and forest photos, local HTML5 video and audio players with download links, an OpenStreetMap embed, a UNESCO quote, and a link-sharing code snippet.
- website/register.html: A GET topic search form and a POST tour booking form with fieldsets, legends, radio buttons, checkboxes, select options, and native HTML5 validation.

## How to Run the Site Locally
1. Move into the website folder:
   `bash
   cd 0x03-html/website
python -m http.server 8000
## Media Credits
- website/images/bilille-mahbuba.jpg: 19th-century portrait of Mahbuba (Bilille) — Wikimedia Commons (Public Domain).
- website/images/sigimo-highlands.jpg: Highland forest view in Jimma Zone — Wikimedia Commons (CC BY-SA 2.0).
- website/images/sigimo-coffee.jpg: Shade-grown Arabica coffee cherries — Wikimedia Commons (CC BY-SA 3.0).
- website/images/divider-leaf.png: Created by Muaz Tahir Aliyi (2026), public domain.
- website/media/sigimo-tour.webm: Natural landscape highland video — Wikimedia Commons (Natural_landscape_(Himachal_Pradesh).webm, CC BY-SA 4.0).
- website/media/sigimo-ambience.mp3: Forest bird ambience audio — Wikimedia Commons (Atmo – Waldatmo Vögel.mp3, CC0 1.0 Universal (Public Domain), Wikimedia Commons (File:Atmo_-_waldatmo_vogel.mp3).

## Hardest Problem Solved
Building a complete four-page travel website and validated booking form using pure HTML with zero CSS or JavaScript while keeping the structure clear and accessible. Using logical headings, semantic landmarks, table scope attributes, and connected <label> elements made every page easy to navigate by keyboard and screen reader.
