# tonyyeboah.com

Personal website of Tony Yeboah, PhD. Plain HTML, CSS and images; no build step.
Published with GitHub Pages. Built by Crescent City Pages.

## Contact form (Formspree)

The form in `index.html` sends through Formspree once `FORMSPREE_ID` is set
(near the bottom of the file, e.g. `const FORMSPREE_ID = 'abcdwxyz';`).
While it is empty, the form opens the visitor's email app instead. If
Formspree ever fails, the page falls back to opening the email app.
A hidden `_gotcha` field filters spam bots.
