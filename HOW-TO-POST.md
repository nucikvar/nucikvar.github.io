# How to write a new post

1. Open your blog repository on github.com and click the **_posts** folder.
2. Click **Add file → Create new file**.
3. Name the file with today's date and a short title, using only plain letters, numbers and dashes:
   `2026-12-20-mana-doma.md`
4. Paste this at the top, then write your text below it:

   ```
   ---
   title: "Raksta virsraksts"
   ---
   Šeit sākas tavs teksts.
   ```

5. Click **Commit changes**. Your post appears on the blog within about a minute.

## Writing tips

- Leave an empty line between paragraphs.
- `## Heading` makes a subheading, `**bold**` makes **bold**, `*italic*` makes *italic*.
- To fix a post, open its file, click the pencil icon, edit, and commit again.
- To delete a post, open its file, click the three dots, and choose **Delete file**.
- Latvian letters (ā, č, ē, ģ, ī, ķ, ļ, ņ, š, ū, ž) work fine in the title and text. Only avoid them in the file name.

## Changing the blog name or "About me"

- Blog name and description: edit `_config.yml`.
- About page: edit `par-mani.md`.
