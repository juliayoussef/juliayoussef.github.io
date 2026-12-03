# Temporarily unpublished content

This directory is excluded from Jekyll builds by `exclude: archive/` in `_config.yml`.

The original content, front matter, URLs, and folder structure are preserved:

- `_posts/writings/`: essays and writing posts
- `_posts/snippets/`: short posts
- `_posts/book-notes/`: book notes
- `_notes/`: individual notes
- `_note_areas/`: note subject pages
- `_pages/writings.md` and `_pages/notes.md`: section pages, including navigation settings

To restore a section, move its files back to the same paths at the repository root. Restore `_notes/`, `_note_areas/`, and `_pages/notes.md` together for the notes section. Restore `_pages/writings.md` with whichever posts should be published. Keep older posts here if only a new science post should appear.

To restore the Home writings button, add this entry to `home_buttons` in `_pages/home.md`:

```yaml
- label: writings
  url: /writings/
```

Home's latest posts section automatically appears when writing posts are present again. Update the Home introduction as appropriate, then build and deploy normally.
