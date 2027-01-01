# Substack Downloader

Keep an offline copy of the Substack newsletters you subscribe to, as Markdown or HTML.

**[Carl Vellotti](https://github.com/carlvellotti/substack-downloader) built this tool.** I use it to feed my own newsletter search. I added `--from-date` and `--to-date`, so I can fetch only the posts I'm missing.

> [!IMPORTANT]
> **This is NOT a piracy tool.**
> *   It can **only** download content you usually have access to.
> *   It does **not** bypass paywalls for newsletters you are not subscribed to.
> *   Its primary use case is archiving your library before you unsubscribe.

## Privacy & Security

*   **Local**: Your cookies, session data and downloaded articles are stored on your computer. Your session is sent only to the newsletter sites you download from.
*   **Safe**: Your credentials are used strictly to authenticate with Substack for downloading your own content.

## Features

- **Personal Archive**: Download all posts from a newsletter to your local machine.
- **Paid Content Support**: Authenticates using your existing subscription to archive subscriber-only posts.
- **Custom Domain Support**: Includes a login helper, so you can sign in yourself on newsletters with their own domain (e.g., `lennysnewsletter.com`).
- **Offline Assets**: Downloads images locally so you can view posts without an internet connection.
- **Markdown Support**: Converts posts to Markdown (`.md`) with local image links.
- **Podcast Skipping**: Option to skip podcast/audio episodes (`--skip-podcasts`).
- **HTML Export**: Saves clean, readable HTML files.

## Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/Karthikram398/Substack-downloader.git
    cd Substack-downloader
    ```

2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Install Playwright browsers:**
    (Required for the login helper)
    ```bash
    playwright install chromium
    ```

## Authentication

Substack uses complex "bot protection" for some domains. This tool provides a **Login Helper** (`login.py`) to make authentication easy.

### Method A: Standard Substacks (e.g., `name.substack.com`)
For most newsletters, you only need to log in once.

1.  Run in your terminal:
    ```bash
    python login.py
    ```
2.  A Chrome window will open. Log in to `substack.com`.
3.  **Go back to the terminal** and press **Enter** to save your session.
4.  This creates `substack_session.json`, which works for **all** standard Substack newsletters.

### Method B: Custom Domains (e.g., `robkhenderson.com`, `lennysnewsletter.com`)
Newsletters with their own domains are isolated "islands" and require their own login.

1.  Run the helper with the URL (all on one line):
    ```bash
    python login.py https://www.lennysnewsletter.com
    ```
2.  A Chrome window will open. Log in to that specific site.
3.  **Go back to the terminal** and press **Enter** to save your session.
4.  This saves a domain-specific session (e.g., `substack_session_www.lennysnewsletter.com.json`) which the scraper will automatically detect and use.

## Usage

**Basic Scrape** (HTML + Markdown + Images):
```bash
python scraper.py --url https://read.substack.com
```

**Markdown Only (Best for Obsidian):**
```bash
python scraper.py --url https://read.substack.com --md-only
```

**Skip Podcasts:**
```bash
python scraper.py --url https://newsletter.pragmaticengineer.com --skip-podcasts
```

**Limit Number of Posts:**
```bash
# Download only the 5 most recent posts
python scraper.py --url https://www.robkhenderson.com --limit 5
```

**Only posts from a date range:**
```bash
python scraper.py --url https://read.substack.com --from-date 2026-01-01 --to-date 2026-03-31
```

## Output

Downloaded posts are saved in the `archive/` directory, organized by domain:

```
archive/
├── read.substack.com/
│   ├── assets/
│   │   ├── image1.jpg
│   │   └── ...
│   ├── 2023-10-01_some-post-title.md
│   └── 2023-10-01_some-post-title.html
└── ...
```

## Disclaimer

This tool is for personal archiving purposes only. Please respect the copyright of the authors and do not redistribute paid content.

---

*Forked from [carlvellotti/substack-downloader](https://github.com/carlvellotti/substack-downloader) — original work by [Carl Vellotti](https://github.com/carlvellotti).*
