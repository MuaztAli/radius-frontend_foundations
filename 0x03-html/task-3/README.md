# Task 3: Tables, Media & Content Elements

## Short Answers

1. **Why your table is real data, and what scope tells a screen reader:**
   The table displays real schedule records (Day, Tour Name, Start Time, and Price) organized in rows and columns rather than using a table for page design. Setting scope="col" on column headers and scope="row" on day headers tells screen readers which headers belong to each data cell as a blind user moves through the table.

2. **Why figure and figcaption are better than a div containing an image and a paragraph:**
   <figure> and <figcaption> directly link the caption to the image in HTML semantics, so browsers and screen readers know the text describes that exact photo rather than being an unrelated paragraph.

3. What a visitor sees when the browser cannot play your video:
   If a browser cannot play the <video> file, it displays the fallback text written inside the <video> tags: a short message plus a clickable download link (<a href="media/sigimo-tour.webm" download>) so the visitor can save and watch the video on their device.

4. The source and credit of every media file:
   - images/bilille-mahbuba.jpg: 19th-century portrait of Mahbuba (Bilille) — Wikimedia Commons (Public Domain).
   - images/sigimo-highlands.jpg: Highland forest view in Jimma Zone — Wikimedia Commons (CC BY-SA 2.0).
   - images/sigimo-coffee.jpg: Shade-grown Arabica coffee cherries — Wikimedia Commons (CC BY-SA 3.0).
   - images/divider-leaf.png: Created by Muaz Tahir Aliyi (2026), public domain.
   - media/sigimo-tour.webm: Natural landscape highland video — Wikimedia Commons (Natural_landscape_(Himachal_Pradesh).webm, CC BY-SA 4.0).
   - media/sigimo-ambience.mp3: Forest bird ambience audio — Wikimedia Commons (Atmo – Waldatmo Vögel.mp3, CC0 / Public Domain).

5. **Why an iframe source must be trusted:**
   An <iframe> embeds an external web page inside your site. An untrusted source could steal user clicks, display fake login forms, track visitors, or run harmful code inside your page.
