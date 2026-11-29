# Task 5: Accessibility, Validation & Debugging Challenge

## Problems Found and Fixed in broken.html

1. **Missing <!DOCTYPE html>:** Without a doctype, browsers switch into quirks mode and render layouts inconsistently. Added <!DOCTYPE html> at the top.
2. **Missing lang attribute on <html>:** Screen readers need <html lang="en"> to read text with the right accent and rules. Added lang="en".
3. **Missing <meta charset="UTF-8"> and viewport meta tag:** Without charset, special characters can break; without viewport, mobile screens zoom poorly. Added both in <head>.
4. **Missing <title>:** Invalid in HTML5 and leaves the browser tab nameless. Added <title>Upcoming Workshop — Radius Events</title>.
5. **Non-semantic <div class="header"> instead of <header> and <main>:** Replaced the generic <div> with semantic <header> and <main> landmarks so screen readers can jump directly to main content.
6. **Two <h1> headings on one page:** A page should have one main <h1>. Changed the top brand label into a <p><strong> inside <header> and kept <h1>Upcoming Workshop</h1> as the single page title.
7. **Skipped heading level (<h1> to <h4>):** Jumping from <h1> to <h4> breaks the page outline. Changed <h4>Details</h4> to <h2>Details</h2>.
8. **Missing alt attribute on <img>:** Screen readers read the raw filename when alt is missing. Added descriptive alt text and used a valid local image path.
9. **Improperly nested tags (<b>...<i>...</b></i>) and non-semantic tags:** Overlapping tags are invalid HTML, and <b>/<i> lack semantic meaning. Replaced them with properly nested <strong> and <em>.
10. **Unclosed <li> tags:** Added closing </li> tags to both list items for clean, valid markup.
11. **Table missing <caption>, <thead>, <tbody>, and <th scope="...">:** Used <caption> and <th scope="col"> / <th scope="row"> instead of plain <td> cells so screen readers understand the row and column headers.
12. **Unclear link text ("Click here") and missing rel="noopener noreferrer":** Screen reader users listing links hear "Click here" without context, and target="_blank" without rel="noopener" is a security risk. Changed link text to "MDN Web Docs" and added rel="noopener noreferrer".
13. **Unlabeled <input> using <span>Email</span>:** Clicking "Email" did not focus the input box. Wrapped the field in a <form>, changed type to email, and connected <label for="workshop-email"> with id="workshop-email".
14. **Clickable <div onclick="send()"> instead of <button>:** Keyboard users cannot reach or press a <div> with Tab and Enter. Replaced it with <button type="submit">Send</button>.

## Keyboard Test Notes
- Tested every page (index.html, about.html, schedule.html, register.html, and fixed.html) using only Tab, Shift+Tab, Enter, Space, and Arrow keys.
- Pressing Tab first focuses the "Skip to main content" link, and pressing Enter jumps straight to #main-content.
- All navigation links, media controls, form inputs, radio buttons, checkboxes, and buttons worked smoothly with the keyboard alone.

## Automated Tools vs. Human Judgment
- Issue found by a tool: The W3C validator flagged missing doctypes/tags/attributes, and Lighthouse/DevTools flagged missing labels or landmarks.
- Thing no automated tool could judge: Whether the alt text on bilille-mahbuba.jpg, sigimo-highlands.jpg, and sigimo-coffee.jpg actually describes what is shown in the pictures accurately.

## What "No ARIA is Better Than Bad ARIA" Means & Why Not to Use aria-expanded on a Static Button
Native HTML elements like <button>, <nav>, <a href="...">, and <input> already work with screen readers and keyboards automatically. Adding wrong or unnecessary ARIA attributes can break that built-in behavior—for example, putting role="button" on a <div> without keyboard support traps keyboard users. Similarly, aria-expanded tells blind users whether a dropdown menu or panel is open or closed; putting aria-expanded on a button that cannot open anything confuses users into thinking hidden content exists when it does not.
