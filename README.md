
# eBook Library — Enhanced (Surprise Pack)

This project is a lightweight, client-side eBook library created for exam projects. It uses only **HTML, CSS, and JavaScript** — no frameworks.

## What's included (Surprise enhancements)
- Modern, responsive UI with animated cards and SVG covers.
- 12 example books with modal preview and "NEW" badges.
- Category filters and search (client-side).
- Accessibility improvements: ARIA attributes, keyboard navigation, focus outlines.
- Keyboard controls for modal: **Enter** to open a focused card, **Esc** to close, **← / →** to navigate between books.
- Lazy-loaded images and simple image skeleton for faster perceived performance.
- Back-to-top button and Recent Releases ribbon.
- Everything runs locally — open `index.html` in a browser (no server required).

## How to run
1. Unzip the project.
2. Open `index.html` in your browser (Chrome/Edge/Firefox).
3. Use the search and filters to explore books. Click a card or focus it and press Enter to open preview.

## Accessibility notes
- All interactive elements have `tabindex` so they are keyboard-focusable.
- Modal implements a basic focus trap and returns focus to the previously focused card on close.
- Images use `loading="lazy"` to defer offscreen loads.

If you'd like, I can:
- Replace SVG covers with your uploaded images
- Add audio narration for book summaries
- Create printable one-page exam notes for a selected book


## More books added
- 12 additional books (total 24) with SVG covers.
- Use the **Load more books** button to reveal extra entries.


## Ratings
- Added 5-star rating system for each book.
- Ratings are stored locally in the browser (localStorage) per book.
- Click or keyboard-activate a star to add your rating. Average and count are displayed.


## Additional Effects
- Added floating particles (canvas) and animated gradient waves overlay.
- Ensured all book cards have star rating widgets.
