# Task 1: Project Setup & Document Foundations

## Project Plan
- Chosen Organisation: Visit Sigimo (Travel Guide to Sigimo woreda, birthplace of Bilille, in Jimma Zone, Oromia, Ethiopia).
- Target Visitors: University students, nature travelers, and families visiting Jimma Zone.
- What Each Page Contains:
  - index.html: Welcome overview of Sigimo, top highlights, nested activity list, three-step bus visit guide from Jimma, and external tourism link.
  - about.html: Articles on Bilille (Mahbuba) of Sigimo, the Sigmo-Geba State Forest, and local honey/coffee farming, plus weather info and quick visitor facts.
  - schedule.html: Weekly tour timetable, captioned photos, local video and audio clips, a map iframe, a UNESCO quote, and an HTML link snippet.
  - register.html: Tour booking registration form with native HTML5 validation and a GET search form.

## Short Answers

1. What is the difference between a tag, an element, and an attribute?
   A tag is the code name inside angle brackets, like <p> or </p>. An element is the full piece of content from the opening tag to the closing tag, like <p>Welcome to Sigimo.</p>. An attribute is extra information added inside the opening tag, like lang="en" or href="#highlights", that changes how the element works.

2. Which void elements did you use, and why do they have no closing tag?
   I used <!DOCTYPE html> (document declaration), <meta>, <img>, <hr>, and <br>. Void elements cannot hold any text or child elements inside them, so HTML does not give them a closing tag.

3. **What does rel="noopener" protect against?**
   When a link opens in a new tab with target="_blank", the new tab can use JavaScript (window.opener) to change the original tab's URL to a fake phishing site. Adding rel="noopener" blocks the new tab from controlling the original page.

4. What can differ between the HTML you wrote and what the Elements panel shows?
   The Elements panel shows the browser's live DOM tree after fixing or organizing your code. If your source file has an unclosed tag, wrong nesting, or a <table> without a <tbody>, the browser automatically inserts or rearranges those tags in the Elements panel.
