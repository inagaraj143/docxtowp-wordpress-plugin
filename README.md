<div align="center">

<img src="images/docxtowp-logo.png" alt="DocxToWP logo" width="96" height="96">

# DocxToWP: import Word documents into WordPress

**Convert Word (.docx), Google Docs and Markdown into WordPress posts without losing the formatting.**

A WordPress plugin that turns a Word document into a real WordPress post, page or custom post type. Headings, lists, tables, images, footnotes and links arrive as proper Gutenberg blocks, not pasted HTML.

[Website](https://docxtowp.com/?utm_source=github&utm_medium=readme&utm_campaign=header) · [Free plugin on WordPress.org](https://wordpress.org/plugins/docxtowp/) · [Documentation](https://docxtowp.com/docs?utm_source=github&utm_medium=readme&utm_campaign=header) · [Pricing](https://docxtowp.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=header) · [Blog](https://docxtowp.com/blog?utm_source=github&utm_medium=readme&utm_campaign=header) · [Changelog](https://docxtowp.com/changelog?utm_source=github&utm_medium=readme&utm_campaign=header) · [Donate](https://docxtowp.com/sponsor?utm_source=github&utm_medium=readme&utm_campaign=header)

[![WordPress.org plugin version](https://img.shields.io/wordpress/plugin/v/docxtowp?label=WordPress.org&logo=wordpress&logoColor=white&color=21759b)](https://wordpress.org/plugins/docxtowp/)
[![Tested up to](https://img.shields.io/wordpress/plugin/tested/docxtowp?logo=wordpress&logoColor=white)](https://wordpress.org/plugins/docxtowp/)
[![WordPress.org rating](https://img.shields.io/wordpress/plugin/stars/docxtowp?label=rating&color=f0b400)](https://wordpress.org/plugins/docxtowp/#reviews)
[![Active installs](https://img.shields.io/wordpress/plugin/installs/docxtowp?label=active%20installs&color=2ea44f)](https://wordpress.org/plugins/docxtowp/advanced/)
[![Downloads](https://img.shields.io/wordpress/plugin/dt/docxtowp?label=downloads&color=0a7bbb)](https://wordpress.org/plugins/docxtowp/advanced/)
![PHP 8.0+](https://img.shields.io/badge/PHP-8.0%2B-777bb4?logo=php&logoColor=white)
[![Donate](https://img.shields.io/badge/donate-sponsor%20DocxToWP-ea4aaa?logo=githubsponsors&logoColor=white)](https://docxtowp.com/sponsor?utm_source=github&utm_medium=readme&utm_campaign=badge)

</div>

> **About this repository.** This repository holds DocxToWP's documentation, screenshots and examples. It is not the plugin's source code. The free plugin is on [WordPress.org](https://wordpress.org/plugins/docxtowp/) (GPL-2.0-or-later). DocxToWP Pro is a commercial plugin sold at [docxtowp.com](https://docxtowp.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=about-note).

---

## Why not just copy and paste from Word?

Pasting a Word document into the WordPress editor brings Word's styling along (`MsoNormal` classes, inline fonts, stray spans) and loses what matters: footnotes disappear, table header rows become ordinary rows, images have to be uploaded one by one, and bold text that looked like a heading is just bold text.

DocxToWP reads the `.docx` file itself instead of the clipboard. Each heading, paragraph, list, table, image and video becomes its own block in the block editor, images go into the Media Library, and you see a preview before anything is published.

## Features

### In the free plugin (and in Pro)

- **Word to WordPress (.docx import)** with headings H1 to H6, bold, italic, underline, ordered and unordered lists, tables, links and inline images.
- **Real Gutenberg blocks.** Every element becomes its own block-editor block, or Classic content if you prefer.
- **Google Docs to WordPress.** Paste a shared Google Docs link and it imports like a Word upload, images included.
- **Markdown to WordPress (.md import)** through the same preview flow, with fenced code, tables and front matter (title, slug, excerpt, tags, categories).
- **Footnotes and endnotes** become WordPress Footnotes, numbered in document order.
- **Tables** become Table blocks, with Word's repeated header rows kept as a real table header.
- **Heading detection in any Word language** (Heading 1, Überschrift 1, Titre 1…) and custom heading styles. The first heading becomes the post title.
- **Images** are extracted and uploaded to the Media Library. Pick a featured image from your computer or the Media Library.
- **Video embeds.** A YouTube or Vimeo link on its own line becomes a playable video.
- **Posts, pages and custom post types,** with status (draft, publish, schedule or private), author, categories and tags.
- **Import SEO check:** a score out of 10 after every import (title and meta description length, slug, focus keyphrase, headings, image alt text, internal links, indexability), with what to fix.
- **No upload cap.** One document at a time, as many times as you like.

### DocxToWP Pro

- **Bulk import** of up to 100 documents (.docx or .md) per run, with a review step and one-click undo.
- **Drip publishing:** schedule a batch across days, weeks or months, with per-document dates and weekday rules.
- **Yoast SEO and Rank Math fields** (SEO title, meta description, focus keyphrase), with templates for a whole batch.
- **AI SEO block:** the SEO suggestions ChatGPT, Claude or Gemini write at the end of an article (keyphrase, SEO title, meta description, slug, alt text, category, tags) go into the SEO fields, not into the post.
- **Featured images matched by filename** (`chapter-01.jpg` pairs with `chapter-01.docx`).
- **Elementor layout import:** editable Elementor containers and widgets instead of one Text Editor widget.
- **WebP optimisation at import,** only when the WebP is smaller, with originals kept.
- **Keep original post dates** from front matter or Word's Created date, for archive migrations.
- **AI agent imports (WordPress MCP server):** Claude Code, Claude Desktop and Cursor can send a post that arrives as a formatted **draft**. The agent cannot publish or delete.
- **AI improves drafts:** Claude or Cursor fixes the failed SEO checks on an imported draft. Every change is saved as a revision you can undo. Off until you turn it on.
- **AI suggests updates to published posts:** the AI works on a copy, and the live post changes only when you approve it. Off until you turn it on.
- **Repair older imports:** one button corrects tags and Yoast fields on posts imported by earlier versions.

## What's new

### DocxToWP Pro 1.6.5: New Screens
<sub>Released December 12, 2026</sub>

A cleaner, simpler look for every DocxToWP Pro screen, with what is new and what is coming shown inside the plugin.

- One header on every screen with the version, your licence and a tab for each screen.
- A feature request form in the header, and a What's New screen with release notes, what is coming next and help articles.
- Settings in tabs and cards with on/off switches, and a tidier Import screen. Tested with WordPress 7.2.

**[See the full Pro changelog →](https://docxtowp.com/changelog?utm_source=github&utm_medium=readme&utm_campaign=changelog)**

### DocxToWP (free) 1.5.5: WordPress 7.2
<sub>Released December 12, 2026</sub>

Tested with WordPress 7.2, and the newest Pro releases on the What's New screen.

- Tested with WordPress 7.2.
- What's New: Pro 1.6.4 (AI improves published posts) and 1.6.5 (new screens) move from Coming next to the Pro release notes.

**[See the full free plugin changelog →](https://docxtowp.com/changelog?utm_source=github&utm_medium=readme&utm_campaign=changelog#free-1.5.5)**

### Roadmap

One feature per release, in the free plugin and Pro on the same day:

| Planned | Free | Pro | Feature |
|---|---|---|---|
| 15 Dec 2026 | 1.5.6 | 1.6.6 | **Picture and table captions** from Word's Insert Caption become real block captions |
| 18 Dec 2026 | 1.5.7 | 1.6.7 | **Section groups:** each heading and its content wrapped in a `<section>`, nested by level (optional). Pro also adds sections to existing posts in bulk, by post type and category |
| 20 Dec 2026 | 1.5.8 | 1.6.8 | **Footnote pop-ups** on hover or tap |
| 22 Dec 2026 | 1.5.9 | 1.6.9 | **More embeds:** Dailymotion, TED, TikTok, Spotify and SoundCloud |
| 26 Dec 2026 | | 1.6.10 | **SEOPress** support and image links downloaded into the Media Library |
| January 2027 | | 1.7.0 | **WP-CLI:** `wp docxtowp import`, `bulk` (with a dry run) and `repair` |
| January 2027 | | 1.7.1 | **Linked documents:** posts stay in sync with their Google Doc; changes wait for your approval |

**[See the development roadmap →](https://docxtowp.com/changelog?utm_source=github&utm_medium=readme&utm_campaign=roadmap#roadmap)** · Missing something? **[Request a feature →](https://docxtowp.com/feature-request?utm_source=github&utm_medium=readme&utm_campaign=roadmap)**

## Reviews on WordPress.org

Rated ★★★★★ by every reviewer so far. These are all the reviews on [WordPress.org](https://wordpress.org/plugins/docxtowp/#reviews), quoted as written.

> **★★★★★ [I saved so much time thanks to this plug-in!](https://wordpress.org/support/topic/i-saved-so-much-time-thanks-to-this-plug-in/)**<br>
> This plug-in allows me to upload documents that can become posts drafts in a click. Very well done, considering it also work with Elementor. On top of this the support has been fast and very helpful! Much recommended.<br>
> <sub>enea2, November 21, 2026</sub>

> **★★★★★ [Great for Markdown Files](https://wordpress.org/support/topic/great-for-markdown-files/)**<br>
> This plugin is saving me heaps of time. It is especially useful for uploading markdown files I've created in Joplin.<br>
> <sub>seeds2sow, September 24, 2026</sub>

> **★★★★★ [Great app](https://wordpress.org/support/topic/great-app-814/)**<br>
> works great when i transfer article for my news website!<br>
> <sub>pigeonsgt, August 31, 2026</sub>

> **★★★★★ [Great plugin](https://wordpress.org/support/topic/great-plugin-41638/)**<br>
> Great plugin, thank you.<br>
> <sub>Marko6548, July 16, 2026</sub>

[See all reviews on WordPress.org](https://wordpress.org/support/plugin/docxtowp/reviews/) · Used DocxToWP? [Leave an honest review](https://wordpress.org/support/plugin/docxtowp/reviews/#new-post)

## Screenshots

| Upload the documents | Map titles, SEO and featured images |
|---|---|
| ![Bulk DOCX import, step 1: upload Word documents to WordPress](images/bulk-docx-import-wordpress-step-1.webp) | ![Bulk DOCX import, step 3: SEO fields and updates](images/bulk-docx-import-seo-updates-step-3.webp) |

| Schedule the batch | Import history with undo |
|---|---|
| ![Bulk DOCX import, step 4: drip schedule for imported posts](images/bulk-docx-import-schedule-step-4.webp) | ![Bulk DOCX import, step 6: import history with one-click undo](images/bulk-docx-import-history-step-6.webp) |

| An AI-written draft, as real blocks | SEO fields filled in |
|---|---|
| ![A draft sent by Claude, shown in the WordPress block editor](images/draft-in-block-editor.png) | ![Yoast SEO fields filled in on an imported draft](images/draft-yoast-seo-fields.png) |

## Installation

**Free plugin**

1. In WordPress, go to **Plugins → Add New** and search for **DocxToWP**.
2. Click **Install Now**, then **Activate**.
3. Open **DocxToWP** in the admin menu and drop in a `.docx` file.

Or download it from [wordpress.org/plugins/docxtowp](https://wordpress.org/plugins/docxtowp/).

**Pro**

Buy a licence at [docxtowp.com/pricing](https://docxtowp.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=install), upload the Pro zip under **Plugins → Add New → Upload Plugin**, then activate your licence key. Updates then arrive from the Plugins screen. Step by step: [Activate Pro](https://docxtowp.com/docs/activate-pro?utm_source=github&utm_medium=readme&utm_campaign=install).

**Requirements:** WordPress 6.0 or later, PHP 8.0 or later.

## Example workflows

### 1. Import one Word document as a WordPress post

1. Write in Word using real heading styles (Heading 1, Heading 2…), not just bold text.
2. Upload the `.docx` in DocxToWP and check the preview and the SEO score.
3. Pick the post type, author, categories and status (draft, publish, schedule or private).
4. Import. Images are in the Media Library and footnotes are linked.

Guide: [How to import a Word document into WordPress](https://docxtowp.com/blog/how-to-import-word-doc-to-wordpress?utm_source=github&utm_medium=readme&utm_campaign=workflows)

### 2. Bulk import 100 Word documents (Pro)

1. Name the images like their documents (`guide-01.docx` and `guide-01.jpg`).
2. Drop all of them into the bulk importer.
3. Review titles, featured images and SEO fields, and apply one template to the whole batch.
4. Choose a drip schedule, for example one post every weekday at 9:00.
5. Import. Undo the whole run from the history if something is wrong.

Guides: [Bulk DOCX import](https://docxtowp.com/blog/bulk-docx-to-wordpress-import?utm_source=github&utm_medium=readme&utm_campaign=workflows) · [Schedule imported posts](https://docxtowp.com/blog/bulk-schedule-wordpress-posts?utm_source=github&utm_medium=readme&utm_campaign=workflows)

### 3. Google Docs to WordPress

Share the Google Doc ("anyone with the link can view"), paste the link into DocxToWP and import it like a Word file.

Guide: [Import from Google Docs to WordPress](https://docxtowp.com/docs/import-from-google-docs-to-wordpress?utm_source=github&utm_medium=readme&utm_campaign=workflows)

### 4. An AI agent writes, a person publishes (Pro)

Connect Claude Code, Claude Desktop or Cursor to your site's DocxToWP MCP server. The agent sends Markdown or a Word document, and it arrives as a formatted draft with categories, tags and SEO fields. A person reviews and publishes it. The agent cannot publish or delete posts.

Guides: [Connect Claude to WordPress with MCP](https://docxtowp.com/blog/connect-claude-to-wordpress?utm_source=github&utm_medium=readme&utm_campaign=workflows) · [WordPress MCP server](https://docxtowp.com/wordpress-mcp?utm_source=github&utm_medium=readme&utm_campaign=workflows) · [Let AI improve WordPress drafts](https://docxtowp.com/blog/let-ai-improve-wordpress-drafts?utm_source=github&utm_medium=readme&utm_campaign=workflows)

## Free vs Pro

| | Free | Pro |
|---|:---:|:---:|
| Word (.docx), Markdown and Google Docs import | ✅ | ✅ |
| Gutenberg blocks, tables, footnotes, images, videos | ✅ | ✅ |
| Posts, pages and custom post types | ✅ | ✅ |
| Import SEO check (score out of 10) | ✅ | ✅ |
| Documents per import | 1 | up to 100 |
| Drip scheduling | | ✅ |
| Yoast SEO / Rank Math fields and batch templates | | ✅ |
| AI SEO block read into the SEO fields | | ✅ |
| Featured images matched by filename | | ✅ |
| Elementor layout import | | ✅ |
| WebP optimisation at import | | ✅ |
| Keep original post dates | | ✅ |
| AI agent imports (MCP: Claude Code, Claude Desktop, Cursor) | | ✅ |
| AI improves drafts and suggests updates to published posts | | ✅ |
| Import history with one-click undo | | ✅ |
| Email support from the developer | | ✅ |

Licences and current prices: [docxtowp.com/pricing](https://docxtowp.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=free-vs-pro)

## Free tools

Free online tools by the same developer. No sign-up. The document tools run in your browser, so your files are never uploaded.

### Word to WordPress tools

**[DOCX to WordPress Gutenberg Blocks Converter](https://docxtowp.com/free-tools/docx-to-gutenberg?utm_source=github&utm_medium=readme&utm_campaign=free-tools)**<br>
Turn a Word document into real Gutenberg blocks you can paste into WordPress: headings, lists, tables and images, not one big Classic block.<br>
<sub>Use it for: convert DOCX to Gutenberg blocks · Word to WordPress blocks · paste Word into the block editor</sub>

**[Word Heading Checker](https://docxtowp.com/free-tools/word-heading-checker?utm_source=github&utm_medium=readme&utm_campaign=free-tools)**<br>
Find headings in a Word document that are only bold text. Those import as plain paragraphs and take your page structure with them.<br>
<sub>Use it for: check Word heading styles · Word headings not importing to WordPress · fix document heading structure</sub>

**[Clean Word HTML, Free Online Cleaner](https://docxtowp.com/free-tools/clean-word-html?utm_source=github&utm_medium=readme&utm_campaign=free-tools)**<br>
Strip the `mso-` styles, empty spans and Office tags out of HTML pasted from Word, and keep the structure that matters.<br>
<sub>Use it for: clean Word HTML · remove MsoNormal and mso- styles · remove Word formatting before pasting into WordPress</sub>

### Markdown tools

**[Word to Markdown Converter (DOCX to MD)](https://docxtowp.com/free-tools/word-to-markdown?utm_source=github&utm_medium=readme&utm_campaign=free-tools)**<br>
Turn a `.docx` into clean Markdown in your browser, with headings, lists, tables and links kept. No Pandoc, nothing uploaded.<br>
<sub>Use it for: convert Word to Markdown · DOCX to MD online · Word to Markdown without Pandoc</sub>

**[Markdown File Viewer: Open and Preview .md Online](https://docxtowp.com/free-tools/markdown-preview?utm_source=github&utm_medium=readme&utm_campaign=free-tools)**<br>
Open a `.md` file and see it rendered: headings, lists, tables and code, with the source one click away. Nothing is uploaded.<br>
<sub>Use it for: open an MD file · Markdown viewer online · preview Markdown in the browser</sub>

**[Markdown Formatter, Preview and Download .md](https://docxtowp.com/free-tools/markdown-formatter?utm_source=github&utm_medium=readme&utm_campaign=free-tools)**<br>
Format messy Markdown, preview how it renders, then download the `.md`. Fixes list numbering, bullets and underlined headings.<br>
<sub>Use it for: Markdown formatter online · fix Markdown formatting · tidy and beautify a .md file</sub>

### SEO and site checks

**[AI SEO Checker for Blog Posts](https://docxtowp.com/free-tools/ai-seo-checker?utm_source=github&utm_medium=readme&utm_campaign=free-tools)**<br>
Paste an article from ChatGPT, Claude or Gemini. See which SEO basics it misses and what the AI left behind, then copy a prompt that fixes it.<br>
<sub>Use it for: check AI-written content for SEO · ChatGPT blog post SEO checker · on-page SEO checklist for a blog post</sub>

**[WordPress Launch Checklist Tool](https://docxtowp.com/free-tools/wordpress-launch-check?utm_source=github&utm_medium=readme&utm_campaign=free-tools)**<br>
Is your site ready to go live? Real tests on speed, search, broken links, HTTPS, security headers and WordPress settings, with a fix for each. This one runs on the server: it fetches your site's public pages, the way a visitor would.<br>
<sub>Use it for: WordPress launch checklist · check a WordPress site before going live · website pre-launch audit</sub>

All tools: [docxtowp.com/free-tools](https://docxtowp.com/free-tools?utm_source=github&utm_medium=readme&utm_campaign=free-tools)

## Recent guides from the blog

- [How to Convert Word to Gutenberg Blocks Without a Plugin](https://docxtowp.com/blog/word-to-gutenberg-blocks-without-plugin?utm_source=github&utm_medium=readme&utm_campaign=blog)
- [How to Remove Word Formatting From WordPress Posts](https://docxtowp.com/blog/remove-word-formatting-wordpress?utm_source=github&utm_medium=readme&utm_campaign=blog)
- [How to Convert Word to Markdown: 5 Free Ways Compared](https://docxtowp.com/blog/convert-word-to-markdown?utm_source=github&utm_medium=readme&utm_campaign=blog)
- [How to Update Old WordPress Posts With AI, Safely](https://docxtowp.com/blog/update-old-wordpress-posts-with-ai?utm_source=github&utm_medium=readme&utm_campaign=blog)
- [AI-Written Blog Post SEO Checklist: 10 Checks Before You Hit Publish in WordPress](https://docxtowp.com/blog/ai-blog-post-seo-checklist?utm_source=github&utm_medium=readme&utm_campaign=blog)
- [How to Move Word Tables to WordPress Without Breaking Them](https://docxtowp.com/blog/word-tables-to-wordpress?utm_source=github&utm_medium=readme&utm_campaign=blog)

All posts: [docxtowp.com/blog](https://docxtowp.com/blog?utm_source=github&utm_medium=readme&utm_campaign=blog)

## Documentation

- [Installation](https://docxtowp.com/docs/installation?utm_source=github&utm_medium=readme&utm_campaign=docs)
- [Import a document](https://docxtowp.com/docs/import-a-document?utm_source=github&utm_medium=readme&utm_campaign=docs)
- [What imports, and how](https://docxtowp.com/docs/what-imports?utm_source=github&utm_medium=readme&utm_campaign=docs)
- [Import from Google Docs](https://docxtowp.com/docs/import-from-google-docs-to-wordpress?utm_source=github&utm_medium=readme&utm_campaign=docs)
- [Document details and SEO](https://docxtowp.com/docs/document-details-and-seo?utm_source=github&utm_medium=readme&utm_campaign=docs)
- [Bulk import](https://docxtowp.com/docs/bulk-import?utm_source=github&utm_medium=readme&utm_campaign=docs)
- [Elementor layout](https://docxtowp.com/docs/elementor-layout?utm_source=github&utm_medium=readme&utm_campaign=docs)
- [Connect an AI agent](https://docxtowp.com/docs/ai-agents?utm_source=github&utm_medium=readme&utm_campaign=docs): [Claude Code](https://docxtowp.com/docs/connect-claude-code?utm_source=github&utm_medium=readme&utm_campaign=docs) · [Claude Desktop](https://docxtowp.com/docs/connect-claude-desktop?utm_source=github&utm_medium=readme&utm_campaign=docs) · [Cursor](https://docxtowp.com/docs/connect-cursor?utm_source=github&utm_medium=readme&utm_campaign=docs)
- [Activate Pro](https://docxtowp.com/docs/activate-pro?utm_source=github&utm_medium=readme&utm_campaign=docs)
- [Settings](https://docxtowp.com/docs/settings?utm_source=github&utm_medium=readme&utm_campaign=docs)

## FAQ

**How do I import a Word document into WordPress?**
Install the free DocxToWP plugin, open DocxToWP in the admin menu, upload the `.docx` file, check the preview and import. Headings, lists, tables, images and footnotes become Gutenberg blocks.

**Is DocxToWP free?**
Yes. The free plugin on WordPress.org imports one document at a time, with no upload cap. Pro adds bulk import, scheduling, SEO fields, Elementor and AI agent imports.

**Why does pasting from Word break my WordPress formatting?**
The clipboard carries Word's page styling and drops footnotes and table header rows. DocxToWP reads the `.docx` file instead, so the structure comes through as clean blocks.

**My Word headings import as normal text. Why?**
They are probably bold paragraphs rather than real heading styles. Apply Heading 1, Heading 2 and so on in Word, or check the file with the free [Word heading checker](https://docxtowp.com/free-tools/word-heading-checker?utm_source=github&utm_medium=readme&utm_campaign=faq).

**Does it keep images, tables and footnotes?**
Yes. Images go to the Media Library, tables become Table blocks with their header rows, and footnotes become WordPress Footnotes.

**Can I import Google Docs or Markdown files?**
Yes, both in the free plugin. Paste a shared Google Docs link, or upload a `.md` file; front matter fills in the slug, excerpt, tags and categories.

**Does it work with custom post types?**
Yes: posts, pages and any registered public custom post type.

**Can an AI publish to my site with it?**
No. With Pro's MCP server, Claude Code, Claude Desktop or Cursor create drafts. Changes to a published post wait as a copy until you approve them. A person always publishes.

**How is it different from Mammoth, Wordable or copy-paste?**
See the comparison: [DocxToWP alternatives](https://docxtowp.com/alternatives?utm_source=github&utm_medium=readme&utm_campaign=faq).

## Support and feedback

- **Questions and bugs (free plugin):** the [WordPress.org support forum](https://wordpress.org/support/plugin/docxtowp/)
- **Pro support:** [support@docxtowp.com](mailto:support@docxtowp.com)
- **Feature ideas:** [docxtowp.com/feature-request](https://docxtowp.com/feature-request?utm_source=github&utm_medium=readme&utm_campaign=support), or open an issue in this repository
- **Docs typo or a broken link here?** Pull requests to this repository are welcome.

## Donate and support the project

DocxToWP is built and maintained by one independent developer, and the free plugin stays free. If it saves you time:

- **[Donate or sponsor DocxToWP](https://docxtowp.com/sponsor?utm_source=github&utm_medium=readme&utm_campaign=donate)** to fund new features and keep the free plugin maintained.
- Star this repository ⭐ so other people find it.
- Leave an honest review on [WordPress.org](https://wordpress.org/plugins/docxtowp/#reviews).

---

<div align="center">

Made by [Nagaraj](https://docxtowp.com/about?utm_source=github&utm_medium=readme&utm_campaign=footer), an independent WordPress plugin developer · [docxtowp.com](https://docxtowp.com/?utm_source=github&utm_medium=readme&utm_campaign=footer) · [Donate](https://docxtowp.com/sponsor?utm_source=github&utm_medium=readme&utm_campaign=footer) · [@Nagaraj_Dev143](https://x.com/Nagaraj_Dev143)

</div>
