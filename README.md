# IndiSys

Static website for IndiSys, an initiative to strengthen systems research in India.

## Repository structure

- `index.html` introduces IndiSys and links to both events.
- `faculty-workshop-2026/index.html` describes the online workshop.
- `student-parliament-2027/index.html` describes the proposed parliament.
- `assets/css/style.css` styles all three pages.
- `README.md` documents maintenance and publishing.

## Local preview

From the repository root, run `python3 -m http.server 8000 --bind 127.0.0.1`
and open <http://127.0.0.1:8000/>. Stop the server with Ctrl+C.
No build or JavaScript is required.

## Updating events

Edit the event’s index.html and keep the homepage summary in sync.
Label tentative details clearly and confirm roles before listing speakers.
To add an event, copy an event directory to a new lowercase, hyphenated
directory. Update the title, heading, content and navigation, including
aria-current on the active link. Add a homepage link and update navigation
on every page. Use relative directory links with trailing slashes.
Check links and preview at mobile and desktop widths before publishing.

## Publishing

GitHub Pages publishes the root of main at <https://indisys-org.github.io/>.
Pushing changes to main triggers publication. The planned custom domain
is <https://indisys.org/>. Relative links work on either domain.
