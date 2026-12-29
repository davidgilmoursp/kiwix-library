# How it works

[← Back to the README](../README.md)

```
browser ──► kiwix-library :8080 ──► kiwix-serve :8080 (internal)
                 │
                 ├── /                  Home, Search, Library (home.html)
                 ├── /nas-library/      Book Store (library.html)
                 ├── /nas-library/podcasts  Podcast Store (podcasts.html, podcasts.py)
                 ├── /nas-library/api/epub  EPUB upload and conversion (epub.py, reader.html)
                 ├── /nas-library/api/epub-folders  EPUB folders (folders.py, epubfolders.js)
                 ├── /nas-library/maps  Map Store (maps.html, maps.py)
                 ├── /nas-library/api/links  your sidebar links (links.py)
                 ├── /classic           stock Kiwix home page
                 └── everything else    proxied to kiwix-serve (reading, search, OPDS)
```

- Books live in one folder (`ZIM_DIR`) together with `library.opds`. The front end adds and removes books with `kiwix-manage`. `kiwix-serve` runs with `--monitorLibrary`, so changes show up without a restart.
- Downloads come only from Kiwix's own servers and mirrors. Each file is checked against the SHA-256 in its Kiwix metalink before it is added.
- **Rename** changes the display title only. The file name stays the same, so automatic updates keep working. Titles are stored in `ZIM_DIR/.titles.json`.
- **Remove** asks for confirmation, unregisters the book and deletes its file.
- **Download ZIM** streams the `.zim` file to your computer. **Download EPUB** does the same with the original EPUB. It shows only when that file is available: kept after the upload, or in the folder books are added from.
- The update check runs once a week, or on demand from **Book Store → Automatic Updates → Check Now**. The old version is deleted only after the new one is verified and live.
- **Podcasts**: rss.com has no public directory API, so the Podcast Store reads its public community pages and each show's public RSS feed. **Get** downloads the latest 10, 25, 50 or all episodes (only from rss.com and the CDN it redirects audio to), then writes `podcast.rss.com_<show>_<YYYY-MM>.zim` with libzim: a show page, one page per episode with an `<audio>` player and notes, the cover, and a full-text index. Getting the same show again later builds a fresh file and replaces the old one once the new one is live. Episode notes are sanitised (no scripts, styles or remote images) before they go into the ZIM.
- **Any RSS feed**: paste a podcast's RSS feed address (`https://…`, `feed://…` or just `host/path`) into the Podcast Store search box and press Enter. The show opens in the same details sheet and **Get** works the same way, writing `podcast.feed-<id>_<YYYY-MM>.zim`. Pasted feeds are remembered in `.downloads/podcast-feeds.json` and shown under **Your Feeds** on the store front. Their feed, cover and episodes may come from any host, but only from public internet addresses: every request and redirect is checked, so a pasted URL cannot make the NAS fetch anything on your home network.
- Pasted feeds can be taken off **Your Feeds** with their **•••** menu. Episodes you already got stay in the library.
- **.zim links**: paste a `.zim` URL into the Book Store's search bar and press Return to download it to the NAS.
- **EPUBs**: in the **Book Store**, press **+** in the search bar and choose **Upload EPUBs…**, or drag them onto the search bar. The file is uploaded to the server, checked (DRM-protected EPUBs are refused), and converted: each chapter becomes an HTML page, the cover becomes the book's cover and 48×48 illustration, and a reader page (`reader.html`) becomes the main page. `zimwriterfs` packs it into `epub_<title>-<id>_<YYYY-MM>.zim` with a full-text index, in the **My books** collection. Adding the same EPUB again replaces the older file. Reading position, bookmarks and reader settings are kept in the browser. Kiwix full-text search finds text in these books too, and a result opens in the reader at that chapter.
- **EPUB folders**: press **+** in the Book Store's search bar and choose **EPUB Folders…**. Both options are off until you turn them on, and you can use one or both:
  - **Keep original EPUBs** saves a copy of each upload as `Author - Title.epub` in the folder you choose. Existing files are never replaced. Without this, the uploaded EPUB is deleted once it is converted.
  - **Add books from a folder** converts every EPUB in a folder and its subfolders, then looks for new ones every 5 minutes. The files are only read, never changed, moved or deleted. A book is added once, even if both options use the same folder. Taking an EPUB out of the folder leaves its book in the library. Removing the book from the library leaves the EPUB alone, and the book isn't added again unless you upload it.

  The library can only see folders you mount under `/folders` in the `library` service, for example `- /path/to/Ebooks:/folders/Ebooks:ro`. Leave out `:ro` for the folder that keeps originals. The choices are stored in `ZIM_DIR/.epub-folders.json`.
- **Maps**: the Map Store reads the public StreetZim catalogue page (cached for 6 hours). **Get** looks up the map's file on archive.org, downloads `osm-<area>-<YYYY-MM-DD>.zim` only from archive.org, checks it against archive.org's SHA-1 and adds it to the library, where it shows on the **Maps** shelf. Opening a map loads StreetZim's MapLibre viewer from inside the ZIM, so search, directions and the map itself work offline. The weekly update check also gets newer releases of maps you have and deletes the older file once the new one is live. Map data is © OpenStreetMap contributors (ODbL); the optional satellite layer comes from EOxCloudless, which is for non-commercial use.
- **Links**: **New Link** at the bottom of the sidebar adds a page with a name, an address and how it opens: **In a New Tab**, or **Inside the Library**, where the page fills the window next to the sidebar with **Reload** and **Open in New Tab** buttons. Each link's **•••** menu can edit, move or remove it. Links are saved in `ZIM_DIR/.links.json`, so every device sees them. When you save a link the NAS opens the page once, to read its title, save its icon to `ZIM_DIR/.link-icons/` and check whether it allows being shown inside another page (`X-Frame-Options` and `Content-Security-Policy: frame-ancestors`). Many sites don't (DSM and Home Assistant, for example); those can only open in a new tab. Pages are never routed through the NAS: an embedded page loads straight from its own server in a sandboxed frame. Self-signed certificates are accepted for that one check, since only the page's headers, title and icon are read.
- Files you add to or delete from the folder by hand are picked up within an hour.
- `kiwix-serve` is pinned to version 4.0.0, the same as the front end, because both use `library.opds`. **Updating from a version that used `library.xml`:** Kiwix 4 no longer reads that file. In your `docker-compose.yml`, change the `kiwix` service's image to `ghcr.io/kiwix/kiwix-tools:4.0.0` and both `library.xml` paths to `library.opds`, and update the front end at the same time. It builds `library.opds` from the `.zim` files in the folder on first start. The old `library.xml` is left alone and no longer used.
