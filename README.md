# Kiwix Library

A clean, book-shop style front end for [Kiwix](https://kiwix.org), the offline reader for Wikipedia, Stack Exchange, Project Gutenberg, TED and thousands of other sites.

It runs next to the official `kiwix-serve` in Docker and adds:

- **Home** with "Start Reading", "New & Trending" and a shelf for each collection
- **Search** across your books, with one-click full-text search inside any of them
- **Library** grid with covers, sizes and a menu to **rename**, **download** or **remove** each book
- **Book Store** that browses the whole [library.kiwix.org](https://library.kiwix.org) catalogue and downloads books straight to your server
- **Podcast Store**, laid out like a podcast app (featured shows, Top Shows, New Shows, genres), that browses the [rss.com community](https://rss.com/community/) directory and turns any podcast into an offline book (or paste any podcast's RSS feed URL): every episode with its notes, artwork and an audio player, full-text searchable in Kiwix
- **Your own EPUBs**: drop an EPUB you own on the Book Store's search bar (or press its **+** and choose **Upload EPUBs…**) and it is converted on the server into a ZIM with [zimwriterfs](https://github.com/openzim/zim-tools), then opens in a Books-style reader: page turns, two-page spreads, themes (Original, Quiet, Paper, Bold, Calm, Focus) with light and dark versions, text size, fonts, spacing and margins, contents, bookmarks and search
- **EPUB folders**: keep the original of every EPUB you upload in a folder of your choice, or pick an existing folder of EPUBs and have it added to the library automatically, with the files left untouched
- **Map Store** that browses the [StreetZim](https://streetzim.web.app/) catalogue of offline OpenStreetMap maps (continents, regions, countries, US states and cities) and downloads them to your server, with a **Maps** shelf in the Library: search places, get directions and explore with no internet
- **Your own links** in the sidebar: add any page, like an app on your home network, and open it in a new tab or inside the library next to your books
- **Automatic updates** that replace a book or map with its newer release once the new file is verified

Everything is plain Python 3 and vanilla HTML/CSS/JS, with no build step. The only third-party packages are [python-libzim](https://github.com/openzim/python-libzim) and Pillow, used to write podcast ZIM files, plus the `zimwriterfs` binary from [zim-tools](https://github.com/openzim/zim-tools) for EPUBs (the Docker image downloads it).

![Home](docs/screenshots/home.png)

| Search | Library |
| --- | --- |
| ![Search](docs/screenshots/search.png) | ![Library](docs/screenshots/library.png) |

![Book Store](docs/screenshots/store.png)

| Podcast Store | Podcast details |
| --- | --- |
| ![Podcast Store](docs/screenshots/podcasts.png) | ![Podcast details](docs/screenshots/podcast-show.png) |

| EPUB reader | Themes & Settings |
| --- | --- |
| ![EPUB reader](docs/screenshots/reader.png) | ![Reader themes and settings](docs/screenshots/reader-themes.png) |

| EPUB folders | Download the original |
| --- | --- |
| ![EPUB Folders sheet](docs/screenshots/epub-folders.png) | ![Download EPUB in a book's menu](docs/screenshots/epub-download.png) |

![Map Store](docs/screenshots/map-store.png)

| Maps | An offline map |
| --- | --- |
| ![Maps shelf](docs/screenshots/maps.png) | ![Offline map viewer](docs/screenshots/map-viewer.png) |

| A link shown inside the library | Adding a link |
| --- | --- |
| ![A link shown inside the library](docs/screenshots/links-embedded.png) | ![New Link sheet](docs/screenshots/links-new.png) |

## Quick start

You need Docker with Compose.

```bash
git clone https://github.com/<you>/kiwix-library.git
cd kiwix-library
mkdir zims            # or point the volumes in docker-compose.yml at your existing .zim folder
docker compose up -d --build
```

Open <http://localhost:8080>. Any `.zim` files already in the folder are picked up on start. Get more from the **Book Store**.

### Set it up with an AI agent

You can also have a coding agent set it up for you, such as Claude Code, Codex or Cursor. Copy the prompt below into an agent that can run commands on the machine that should host the library, like your NAS, home server or computer.

````text
Set up Kiwix Library (https://github.com/NunoFilipeSantos/kiwix-library) on this machine from scratch.
Kiwix Library is a Books-style web front end for kiwix-serve. It runs as two Docker containers defined in
docker-compose.yml: "library" (the front end, built from ./app) and "kiwix" (the official kiwix-serve).

Before you change anything, ask me:
1. Which folder should hold the books (.zim files)? If I already have .zim files, use that folder.
   Otherwise create a new one, e.g. ./zims inside the project.
2. Which port should the library use? The default is 8080.
3. Should it build the image locally (default), or use the prebuilt image
   ghcr.io/nunofilipesantos/kiwix-library:latest (see "Deploying with a prebuilt image" in the README)?

Then:
- Check that Docker and Docker Compose v2 are installed and running (`docker compose version`).
  If they are missing, tell me how to install them for this OS or NAS, and stop. Don't install
  system packages without asking me.
- Clone the repo, or pull it if it is already there, and read README.md and docker-compose.yml.
- In docker-compose.yml, change only what my answers need: the two `./zims:/zims` volume lines
  (keep `:ro` on the kiwix service) and the published port of the library service ("<port>:8080").
  Leave the internal port 8080 and the other settings alone.
- Make sure the books folder exists and the containers can write to it. The library service writes
  library.opds, downloads and converted EPUBs there.
- Run `docker compose up -d --build`. The build downloads zimwriterfs from download.openzim.org and
  Python packages from PyPI, so it needs internet access.
- Check that it works:
  - `docker compose ps` shows both containers running.
  - `docker logs kiwix-library` shows "listening on 8080".
  - `curl -s http://localhost:<port>/ | head` returns the Home page.
  - `curl -s "http://localhost:<port>/catalog/v2/entries?count=1"` returns XML, which means kiwix-serve answers.
    It waits until library.opds exists, so give it a minute on first start.
- If something fails, read the logs of both containers, fix the cause and try again. Don't delete or
  move anything in the books folder.

When you are done, tell me the URL to open (with this machine's LAN address), where the books are
stored, and how to update later (`git pull && docker compose up -d --build`). Remind me that it has no
login: keep it on the home network or put it behind a reverse proxy with authentication. Don't open the
port to the internet.
````

## How it works

See [How it works](docs/how-it-works.md) for how the pieces fit together, what each feature does and where its files are kept, and how to update from a version that used `library.xml`.

## Configuration

Environment variables of the `library` service:

| Variable | Default | Meaning |
| --- | --- | --- |
| `ZIM_DIR` | `/zims` | Folder with the `.zim` files and `library.opds` |
| `KIWIX_UPSTREAM` | `kiwix:8080` | Address of `kiwix-serve` |
| `EPUB_FOLDERS` | `/folders` | Where folders that can be picked in **EPUB Folders** are mounted |
| `PORT` | `8080` | Port the front end listens on |

## Security

There is no login. Anyone who can reach port 8080 can download, rename and delete books, add EPUBs, choose which shared folders are used for EPUBs and download the EPUBs added from them, fetch podcasts, download maps, and add or change sidebar links. Keep it on your home network, or put it behind a reverse proxy with authentication.

## Deploying with a prebuilt image

Every push to `main` that touches the app, its tests or `docker-compose.yml` starts the **Build image** workflow. It builds the image, starts it with `docker-compose.yml` and the pinned `kiwix-serve`, and runs `tests/smoke.py`: every page has to load without a script error, a sample EPUB is uploaded, converted, opened in the reader and found by search, another is added from a shared folder and downloaded, and both books are removed. If anything fails, nothing is published. If it all passes, that exact image is published as `ghcr.io/nunofilipesantos/kiwix-library:latest` (and a tag for the commit). Publishing runs in the `nas-deploy` environment, so it waits for approval while that environment has a required reviewer.

To use the prebuilt image, replace `build: ./app` in the `library` service with:

```yaml
    image: ghcr.io/nunofilipesantos/kiwix-library:latest
    labels:
      - com.centurylinklabs.watchtower.enable=true
```

[Watchtower](https://github.com/nicholas-fedor/watchtower), started with `WATCHTOWER_LABEL_ENABLE=true`, then pulls each approved image at its next run. To roll back, pin the `library` service to an earlier commit tag.

## Contributing

Turn on the repo's pre-commit check once per clone:

```sh
git config core.hooksPath .githooks
```

It refuses a commit that adds a private key or a private-network (LAN) IP address. `.gitignore` also keeps keys, `.env` files, logs, backups, local compose overrides, `.zim`/`.epub` files and temp folders out of the repo.

## Credits

Built on [kiwix-tools](https://github.com/kiwix/kiwix-tools) and the [Kiwix library](https://library.kiwix.org). Kiwix and the content it serves are made by their own authors under their own licenses. This project is not affiliated with Kiwix or Apple.

## License

[MIT](LICENSE)
