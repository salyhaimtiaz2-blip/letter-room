# The Letter Room — starter prototype

## Run it
1. Download and unzip this folder.
2. Open `index.html` in a browser.
3. Add a recipient, letter, puzzle and answer.
4. Choose an envelope and select Prepare the letter.
5. Solve the puzzle and scroll the letter.

## What works
- Responsive one-page letter composer and preview
- Handwriting sample upload preview (local only)
- Three envelope colour/design choices
- Envelope flap opening animation
- Puzzle gate in the preview
- Long, scrollable parchment letter

## Important limitation
This is a front-end prototype, not yet the complete public sharing product.
The uploaded handwriting image is NOT yet transformed into the typed text. The displayed
letter uses a generic web handwriting font. Exact handwriting-style rendering needs an
AI image-generation service/API and a server-side integration.

The prototype also does not save letters online or create recipient links. For public
sharing, add a backend/database (a free-tier service such as Supabase can be considered)
to store the generated letter image, puzzle answer securely, and a unique letter ID.
Do not put API keys in browser JavaScript.

## Suggested one-hour next step
Publish this prototype as a static site on GitHub Pages. Then build the AI rendering
and share-link backend as a separate step. GitHub Pages can host the front end for free.
