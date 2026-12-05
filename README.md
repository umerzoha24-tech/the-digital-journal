# The Digital Journal - site backup

Content backup for **The Digital Journal**, a WordPress blog (Astra theme, Rank Math SEO, Contact Form 7) hosted on Pantheon.

This repository stores the site's content as files. It is a backup, not a live website.

## Files

| File | What it is |
|---|---|
| `tdj-content-backup.json` | Everything below in one JSON file: posts, pages, contact form settings and the main menu |
| `post-*.html` | Blog articles in WordPress block-editor format |
| `page-*.html` | About and Contact pages |
| `contact-form-template.txt` | Contact Form 7 form layout |

## Articles

- 10 Practical AI Tools for Everyday Use in 2026
- How to Write Better AI Prompts: A Beginner-Friendly Guide
- How to Use AI for Digital Marketing: A Beginner's Guide
- How to Use AI for Social Media Content (Without Losing Your Voice)

## Restoring

Paste an `.html` file into the WordPress editor's code view (Options > Code editor), or import the JSON with a script that calls the WordPress REST API.
