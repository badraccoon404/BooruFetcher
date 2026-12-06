<p align="center">
  <img src="docs/images/logo.png" width="110" alt="BooruFetcher logo">
</p>

<h1 align="center">BooruFetcher</h1>

<p align="center">
  <b>Mass-download images, GIFs and videos from booru sites - with all their tags saved.</b><br>
  Free &bull; Windows 10 / 11 &bull; nothing to install
</p>

<p align="center">
  <a href="https://github.com/badraccoon404/BooruFetcher/releases/latest"><img src="https://img.shields.io/github/v/release/badraccoon404/BooruFetcher?label=download&color=ff5f8f" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-8a6bff" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/price-free-4fd08a" alt="Free">
  <a href="https://throne.com/badraccoon404"><img src="https://img.shields.io/badge/support-Throne-ff5f8f" alt="Support on Throne"></a>
</p>

> [!WARNING]
> **18+ only.** BooruFetcher can download sexually explicit content and is meant for adults only. Only use it where viewing and downloading adult content is legal, and follow the rules of the sites you use. You are responsible for what you download - see the full [disclaimer](#disclaimer).

<p align="center">
  <img src="docs/images/search-dark.png" width="820" alt="BooruFetcher - Search page">
</p>

---

## Contents

- [What it does](#what-it-does)
- [Supported sites](#supported-sites)
- [Download and install](#download-and-install)
- [Your first download](#your-first-download)
- [Accounts and API keys](#accounts-and-api-keys)
- [Favorites](#favorites)
- [Where your files go](#where-your-files-go)
- [Updating](#updating)
- [Troubleshooting](#troubleshooting)
- [Privacy and safety](#privacy-and-safety)
- [Support the project](#support-the-project)
- [Disclaimer](#disclaimer)
- [License](#license)

---

## What it does

- **Download by tags** - add include and exclude tags as coloured tag pills (artist, character, copyright, ...) that you remove with one click. Names with spaces just work: `illyasviel von einzbern` becomes `illyasviel_von_einzbern`. Pick ratings (safe / questionable / explicit) and file types (images, GIFs, videos).
- **Tag suggestions as you type**, straight from the site and coloured by type (artist, character, copyright, ...). Renamed tags are followed automatically.
- **Live post count** - see how many posts match before you start, and **Estimate size** to see how many new files and how much disk space (checked file by file for up to 200 files). Downloading *everything* asks you to confirm first.
- **Download your favorites** from any supported site - or every post from saved pages / lists of links.
- **All tags saved with every file** - including tag types - so you can search your collection later, for example with **BooruBrowser**.
- **Organised folders** - one library folder with a sub-folder per theme, artist or character. Files already in a folder are skipped.
- **Blacklists** for all sites and per site, with the same coloured tags and `*` wildcards.
- **Original quality** by default, or smaller versions to save space.
- **Gentle on the sites** - waits between downloads and slows down by itself when a site asks it to.
- **Repair tags** - fills in missing tag info and tag types for files you already have.
- **One-click updates**, a **quickstart guide**, a built-in **help and troubleshooting** page and a **dark / light theme**.
- **Built-in safety filter** - content involving minors is always blocked and cannot be turned off.

<p align="center">
  <img src="docs/images/help.png" width="820" alt="Built-in help and troubleshooting">
</p>

---

## Supported sites

| Site | Account needed? | Favorites | Tag types | Notes |
|---|---|---|---|---|
| **Danbooru** | Optional (username + API key) | Yes | Yes | Gold / Platinum accounts can search more tags at once |
| **e621** | Optional (username + API key) | Yes | Yes | |
| **Gelbooru** | **Yes** (user ID + API key) | Via browser helper | Yes | |
| **Rule34** | **Yes** (user ID + API key) | Via browser helper | Yes (slower) | |
| **Hypnohub** | No | Yes (user ID) | Yes | |
| **Safebooru** | No | Yes (user ID) | Yes | |
| **yande.re** | No | Yes (username) | Yes | |
| **Konachan** | No | Yes (username) | Yes | |
| **Realbooru** | No | Yes (user ID) | No | Slower: the site has no API, BooruFetcher reads its pages |
| **Censoredbooru** | No | Yes (user ID) | No | Slower: the site has no API, BooruFetcher reads its pages |

> BooruFetcher is not affiliated with any of these sites.

---

## Download and install

**You need:** Windows 10 or 11. That's it - BooruFetcher runs on PowerShell, which is already part of Windows.

1. Go to the [**latest release**](https://github.com/badraccoon404/BooruFetcher/releases/latest) and download **`BooruFetcher vX.X.zip`** (under *Assets*).
2. **Unblock the zip** (recommended): right-click the zip &rarr; **Properties** &rarr; tick **Unblock** at the bottom &rarr; **OK**.
   *This stops Windows from showing a security warning every time you start the program.*
3. **Extract** the zip into a folder of your choice, for example `C:\Users\<you>\BooruFetcher` or `D:\Programs\BooruFetcher`.
   *Don't run it from inside the zip, and avoid `C:\Program Files` (BooruFetcher needs to be able to update its own files).*
4. Double-click **`Start BooruFetcher.vbs`**.
5. Confirm that you are 18 or older. The **quickstart guide** then walks you through the rest - you can skip it and open it again any time from **Help**.

<p align="center">
  <img src="docs/images/quickstart.png" width="700" alt="Quickstart guide">
</p>

<details>
<summary><b>Windows says "Windows protected your PC" or shows a security warning</b></summary>

This happens with programs downloaded from the internet that aren't from a big company. Unblocking the zip (step 2) prevents it. Otherwise click **More info &rarr; Run anyway** (or **Open**). BooruFetcher is a plain script - you can open `BooruFetcher.ps1` in Notepad and read every line of it.
</details>

<details>
<summary><b>Why is there a .bat file as well?</b></summary>

`Start BooruFetcher.bat` starts the same program, but keeps a console window open. Use it only if BooruFetcher doesn't start - the console then shows the error.
</details>

---

## Your first download

1. **Your library folder** - BooruFetcher comes with a `Library` folder next to the program and uses it straight away. Want it somewhere else? *Library &rarr; Change...* - you can browse, search, or type / paste any path.
2. **Make a folder for this download** with **+ New folder** and select it in **Save into** (or save straight into the library folder).
3. **Choose a site**, type an **include tag** and press **Enter** - it shows up as a coloured tag (click its **x** to remove it, double-click to edit it). Suggestions appear as you type. Add **exclude tags** the same way.
4. Tick the **ratings** and **file types** you want. The number on the right shows how many posts match.
5. Set **How many** (`0` = everything that matches - BooruFetcher asks you to confirm when that's more than 50 posts) and press **Start download**.

Tip: press **Estimate size** first to see how many new files you'd get and how much space they need. With **How many** up to 200, every file is checked, so the size is exact.

---

## Accounts and API keys

Most sites work without an account. You add accounts on the **Accounts** page and press **Test** to check them - the result appears in the log.

| Site | What to enter | Where to find it |
|---|---|---|
| Danbooru | Username + API key | *My Account* &rarr; *API Key* &rarr; View / Generate |
| e621 | Username + API key | *Account / Settings* &rarr; *Manage API Access* |
| Gelbooru | User ID + API key | [Account Options](https://gelbooru.com/index.php?page=account&s=options) &rarr; *API Access Credentials* |
| Rule34 | User ID + API key | [Account Options](https://rule34.xxx/index.php?page=account&s=options) &rarr; *API Access Credentials* |
| Hypnohub, Safebooru, Realbooru, Censoredbooru | User ID (for favorites only) | The number at the end of your profile page's address (`id=...`) |
| yande.re, Konachan | Username (for favorites only) | - |

**Step-by-step instructions for every site** are built into the program: **Help &rarr; Account setup (API keys)**.

> [!IMPORTANT]
> Your API keys are stored only on your PC, in `BooruFetcher.settings.json` next to the program. Don't share that file or screenshots with **Show API keys** turned on.

<p align="center">
  <img src="docs/images/accounts.png" width="700" alt="Accounts - the quickstart guide explains what each site needs">
</p>

---

## Favorites

Choose **My favorites** in the **Download** box. Your include / exclude tags then work as filters on your favorites.

**Rule34 and Gelbooru** don't let programs read favorites pages. For those, choose **Posts from saved pages / links** and press **Copy browser helper**:

1. Open your favorites page in your normal browser (logged in).
2. Press **F12**, click the **Console** tab, paste and press **Enter** *(Chrome / Edge may ask you to type `allow pasting` first)*.
3. The helper reads all your favorites pages and saves a `.txt` list of post numbers to your Downloads folder.
4. In BooruFetcher, press **Load files...** and pick that file.

The helper only reads your favorites pages and saves a list of numbers - nothing else.

---

## Where your files go

```
Library\                               <- comes with BooruFetcher (or any folder you choose)
+-- Artist A\                         <- a folder you made with "+ New folder"
|   +-- rule34_19536559.png           <- site_postnumber.extension
|   +-- danbooru_12594025.jpg
|   +-- image tags\
|       +-- _BooruFetch_index.jsonl   <- every file with its site, rating, link and all tags
|       +-- rule34_19536559.txt       <- (optional) the tags as plain text
+-- _BooruFetch_tag_types\            <- which tag is an artist, character, ...
```

- **Duplicates** are skipped per folder - the same image can be in two folders, but never twice in one.
- **BooruBrowser** reads this structure directly, so you can browse and search your collection like on a booru site.

---

## Updating

BooruFetcher checks for updates every time it starts. The button at the bottom of the sidebar shows **Up to date** - or **Update to vX.X** when a new version is out. Click it and BooruFetcher downloads the update, replaces its program files and restarts.

**Your settings, accounts and downloads are always kept.**

You can also update by hand: download the newest zip from [Releases](https://github.com/badraccoon404/BooruFetcher/releases) and extract it over your old folder.

---

## Troubleshooting

The **Help** page in BooruFetcher has a full troubleshooting guide. The most common problems:

| Problem | Fix |
|---|---|
| **Test says "Access denied (HTTP 401 / 403)"** | Danbooru / e621 need your *username* (not e-mail). Gelbooru / Rule34 need your numeric *user ID* (not username). Copy the key without spaces. |
| **Rule34: "blocked the favorites page"** / **Gelbooru: "No favorites found"** | Use the browser helper - see [Favorites](#favorites). |
| **"The site says we are going too fast (HTTP 429)"** | Raise *Wait between downloads* in **Options**. |
| **"doesn't allow quick tag-type lookups"** | Press **Repair tags** later to fill in the missing tag types. |
| **The folder shows more files than were downloaded** | Windows also counts the files in the `image tags` folder. |
| **A black console window stays open** | Start with `Start BooruFetcher.vbs`, not the `.bat`. |
| **BooruFetcher doesn't open** | Start it with `Start BooruFetcher.bat` to see the error, and check `BooruFetcher.log`. |
| **A site doesn't work in my country** | BooruFetcher connects like your browser does. If a site blocks your country or asks for age verification, it's blocked here too - BooruFetcher doesn't get around that. |

Still stuck? [Open an issue](https://github.com/badraccoon404/BooruFetcher/issues) and include the relevant lines from `BooruFetcher.log` (**remove your API keys and usernames first**).

---

## Privacy and safety

- **No tracking, no ads, no accounts with me.** BooruFetcher only connects to the sites you choose, and to GitHub to check for updates.
- **Everything stays on your PC** - your settings, API keys, downloads and logs.
- **Open and readable** - BooruFetcher is a single PowerShell script you can read in Notepad.
- **Safety filter** - content involving minors is always blocked on every site, in searches, suggestions and downloads. It cannot be turned off.
- **Respectful downloading** - it waits between requests, backs off when sites ask, and identifies itself honestly.

---

## Support the project

BooruFetcher is **completely free**. I make these programs in my free time, and they take quite some effort. If you enjoy BooruFetcher and want to see more programs and future updates, any support is very welcome and truly appreciated.

<p align="center">
  <a href="https://throne.com/badraccoon404"><img src="https://img.shields.io/badge/%E2%99%A5%20Support%20me%20on-Throne-ff5f8f?style=for-the-badge" alt="Support me on Throne"></a>
</p>

You can also find the **♥ Support** button in the top-right corner of BooruFetcher.

---

## Disclaimer

BooruFetcher is a free tool that downloads files other people have posted on public websites. Badraccoon404, the maker of BooruFetcher, does not host, own, upload, control or review any of that content, and is not responsible for what users search for, download, keep or share. **You alone are responsible** for how you use BooruFetcher, for the content you download with it, and for following the laws of your country and the terms of service of the websites you use.

BooruFetcher is meant for **adults (18+) only**. By using it you confirm that you are a legal adult and that viewing adult content is legal where you live.

BooruFetcher is provided **"as is", without any warranty** of any kind. To the extent the law allows, Badraccoon404 is not liable for any damage, data loss, account restriction or legal consequence resulting from its use.

BooruFetcher is not affiliated with, endorsed by or connected to any of the websites it supports. All names and trademarks belong to their owners.

---

## License

Copyright &copy; 2026 Badraccoon404. BooruFetcher is free to download and use - see [LICENSE](LICENSE) for the details.

<p align="center">Made with ♥ by <b>Badraccoon404</b> &bull; Happy fetching!</p>
