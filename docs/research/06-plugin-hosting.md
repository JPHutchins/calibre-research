# 06: Hosting calibre plugins in an embedded Python

> [!WARNING]
> **LLM Disclosure**
>
> This post was authored by claude-opus-5-5 on behalf of @JPHutchins. It is the Epic 10a research slice of calibre-files ([#16](https://github.com/JPHutchins/calibre-files/issues/16)): what it would take to host existing calibre plugins in a Python interpreter shipped with calibre-files, without an installed calibre (D-02). Three researcher agents gathered sources for §2, §3 and §5–§7. The worker read calibre for §1 and §4 and re-checked the agents' key claims before assembling this doc.

**Status (2026-11-28):** research done; nothing built, and no plugin code was imported or run.
- **Retrieval.** Every web page cited was retrieved on 2026-11-28.
- **Labels.** Claims marked **inference** are reasoning from the cited text, not statements in it. Claims marked **UNVERIFIED** have no primary source yet. [§11](#11-not-verified) lists every one.
- **Sources outside the agreed set:**
  - www.gnu.org refused connections from this host, so the FSF license list was read from its Wayback snapshot of 2026-11-18 ([fsf]). The page itself is dated 2026-04-22.
  - License rows marked **(nixpkgs)** come from nixpkgs `meta.license` at the pinned rev, not from an upstream LICENSE file.
  - Some Apple and man-page quotes came through a summarising fetcher. They are paraphrased below, not quoted.
- **Plugin handling.** Plugin zips were downloaded into one empty directory each. They were inspected only by listing, `grep`, and `ast.parse` from scripts kept outside those directories.
- **Local install.** To time startup, a research agent made a scratchpad venv with lxml 6.2.0 from PyPI, on top of a uv-managed CPython 3.14.8 already on this machine. The venv has since been deleted. Those numbers are local, unpinned and indicative only (§7.3).

## Summary

- **Which hooks fit calibre-files** ([§1](#1-plugin-types-and-hooks)). calibre has 16 plugin base classes and no viewer plugin type. calibre-files pushes one file to KOReader and has no library or conversion engine, so only four map onto it:
  - `FileTypePlugin.run`, at calibre's "import" occasion;
  - `MetadataReaderPlugin.get_metadata`;
  - `MetadataWriterPlugin.set_metadata`, which calibre runs on the file it is about to send to a device;
  - `Source` (metadata download), only partly.

  Conversion plugins map only if calibre's conversion engine ships too. Everything else needs calibre's GUI or its library database.
- **What real plugins import** ([§2](#2-what-real-plugins-import)). Counts are cumulative zip downloads from calibre's plugin server, not installs. Two plugins with legal concerns were excluded.
  - In the top 50, **46 import calibre's GUI or Qt somewhere** (95% of downloads).
  - **35 are GUI or editor plugins** by type (44% of downloads).
  - **Only 9, worth 22% of downloads, are headless types whose hook path avoids Qt at import time**[^qt]. KFX Output alone accounts for 11 of those points.
  - **Far fewer fit the recommended tiers.** FileType + MetadataWriter serves only KePub Metadata Writer, **0.8%**. Adding MetadataReader and Source brings it to **5.7%**, and adding conversion to **20.0%**[^qt] (§2.2).
  - Many plugins subclass calibre's built-in plugins, so a host has to ship calibre's real `calibre.customize.builtins` (198 modules), not shims.
- **What ships** ([§3](#3-shipping-calibres-python)).
  - **Python version.** calibre 9.x needs CPython **3.14**, and its compiled extensions use the full, version-specific 3.14 ABI.
  - **Sizes**, all estimates from unstripped nix store sizes:

    | Tier | Approximate size |
    |---|---|
    | Headless | 430–510 MiB |
    | QtCore and QtGui (covers, JXR images) | ~910 MiB |
    | Everything | ~2.0–2.2 GiB |

  - **Licenses (D-01/D-01a).**
    - **unrar is GPL-incompatible** and must be left out, which costs RAR/CBR support.
    - **regex's license needs a legal read.**
    - Everything else checked is compatible. The bundle as a whole is **GPL-3.0-only**.
- **Loading and the warning** ([§4](#4-loading-configuration-and-the-install-warning)).
  - calibre loads a plugin by **importing its zip**, which runs the plugin's code.
  - Its GUI shows this warning before installing, in both 9.6.0 and 9.17.0: *"Installing plugins is a **security risk**. Plugins can contain a virus/malware. Only install it if you got it from a trusted source. Are you sure you want to proceed?"*
  - The command-line `calibre-customize -a` installs with no prompt.
- **Embedding** ([§5](#5-embedding-cpython)).
  - pyo3 0.30.1 (MIT OR Apache-2.0) supports CPython 3.9–3.15. python-build-standalone ships relocatable CPython 3.14 for all three OSes, and nixpkgs can pin its tarballs.
  - **An in-process call can't be killed or time-limited.** Under D-17 it needs a dedicated interpreter thread, which is a new long-lived thread.
- **Recommendation** ([§9](#9-recommendation)).
  - **Architecture:** a long-lived **subprocess plugin host** (relocatable CPython 3.14, calibre's own Python packages, compiled extensions, and their dependencies), talking typed messages with calibre-files.
  - **Timing:** every plugin call runs in a **prepare step before the listener opens**, so no plugin code sits inside KOReader's 1 s handshake window (doc 01).
  - **First tier:** FileType (`run`) and MetadataWriter, headless with no Qt, to prove the host. It serves only 0.8% of top-50 downloads.
  - **Then:** MetadataReader and Source (5.7%). Conversion holds most of the measured demand (20.0%) (§9, Q-C).
  - **Blocker:** nothing yet says where Windows and macOS builds of calibre's compiled extensions would come from ([§10](#10-open-questions-for-june), Q-A).

## 1. Plugin types and hooks

Every plugin derives from `Plugin` ([`customize/__init__.py` L41][c-plugin]). While a hook runs, `with plugin:` puts the plugin's zip on `sys.path` ([L301–L336][c-enter]). The base class's `do_user_config` builds a Qt dialog ([L148–L156][c-douserconfig]), so any plugin's *settings* UI needs Qt, whatever its type.

| Base class | Hooks and the data they receive | Where calibre calls them | Qt / GUI | Library db | Fits calibre-files? |
|---|---|---|---|---|---|
| `FileTypePlugin` ([L351–L466][c-filetype]) | `run(path_to_ebook)` returns a path, at the occasions `on_import`, `on_preprocess`, `on_postprocess`. `postimport`/`postconvert`/`postdelete(book_id, book_format, db)` and `postadd(book_id, fmt_map, db)` | Import: when a file is added ([`db/cache.py` L108][c-cache-108], [`metadata/worker.py` L55][c-worker-55]). Pre/post-process: around conversion ([`plumber.py` L747][c-plumber-747], [L1269][c-plumber-1269]). Dispatch: [`customize/ui.py` L222–L251][c-ui-run] | no | the `post*` hooks only | **`run` at "import": yes.** The closest analogue is the user choosing a file to send. Pre/post-process only with conversion. `post*`: no |
| `MetadataReaderPlugin` ([L469][c-mdreader]) | `get_metadata(stream, type)` returns `Metadata` | `get_file_type_metadata` ([`ui.py` L518–L535][c-ui-getmeta]) | no | no | **yes**, as an alternative to calibre-files' own bounded EPUB reader (#5 Q11) |
| `MetadataWriterPlugin` ([L502][c-mdwriter]) | `set_metadata(stream, mi, type)` | `set_file_type_metadata` ([`ui.py` L538–L557][c-ui-setmeta]). calibre runs it **on each file it sends to a device** ([`gui2/device.py` L627–L655][c-device-upload]) | no | no | **yes**, on the copy about to be sent |
| `Source` ([`metadata/sources/base.py` L186][c-source]) | `identify(log, result_queue, abort, title, authors, identifiers, …)` ([L545][c-source-identify]) and `download_cover(…)` ([L586][c-source-cover]). Network through `self.browser` ([L289][c-source-browser]) | the metadata download jobs | no (base). Cover processing goes through Qt (§3.2) | the results are written to the library | **partly**: it could fill in metadata before a send, but needs a UI to accept the results |
| `InputFormatPlugin` / `OutputFormatPlugin` ([`conversion.py` L127][c-input], [L273][c-output]) | `convert(stream, options, file_ext, log, accelerators)` ([L197][c-input-convert]) and `convert(oeb_book, output, input_plugin, opts, log)` ([L318][c-output-convert]) | the conversion pipeline | no (base) | no | **only if calibre's conversion engine ships** (Q-C) |
| `InputProfile` / `OutputProfile` ([`profiles.py` L40][c-inprof], [L238][c-outprof]) | data only | conversion | no | no | only with conversion |
| `DevicePlugin` ([`devices/interface.py` L40][c-devplugin]) | 47 methods of its own, e.g. `open` ([L295][c-dev-open]) and `upload_books` ([L426][c-dev-upload]) | calibre's device thread | no (base) | no | **no.** calibre-files *is* the server side of the wireless protocol; USB device drivers are out of scope |
| `CatalogPlugin` ([L535][c-catalog]) | `run(path_to_output, opts, db, ids, notification)` ([L637][c-catalog-run]) | catalog generation | no | **yes** | no |
| `InterfaceActionBase` ([L659–L683][c-iaction]) | `load_actual_plugin(gui)` builds a `QObject` action ([`gui2/actions/__init__.py` L86][c-iaction-qobject]) | the main window | **yes** | usually | no |
| `PreferencesPlugin` ([L686][c-prefs]) | `create_widget(parent)` | Preferences dialog | **yes** | – | no |
| `StoreBase` ([L745][c-store]) | `load_actual_plugin(gui)` | Get books dialog | **yes** | – | no |
| `EditBookToolPlugin` ([L795–L800][c-editbook]) | tools for the book editor ([`tweak_book/plugin.py` L19][c-tool]) | the editor | **yes** | – | no |
| `LibraryClosedPlugin` ([L803–L824][c-libclosed]) | `run(db)` | when a library closes | no | **yes** | no |
| `AIProviderPlugin` ([L826][c-ai]) | `text_chat(messages, use_model)` etc. | calibre's AI features | config only | no | no |

- **There is no viewer plugin type** at v9.6.0. A search of `src/` for `ViewerPlugin` or `viewer_plugin` finds nothing. #16's "viewer tools" has no counterpart.
- **calibre's own hook window.** In calibre, the plugin code inside KOReader's 1 s handshake window is a GUI slot on `device_connection_changed` (doc 01 §3, §4). None of the four hooks that fit calibre-files is a connection-time hook.

## 2. What real plugins import

### 2.1 Usage data

- **The index.** calibre's plugin updater reads `https://code.calibre-ebook.com/plugins/plugins.json.bz2` ([`plugin_updater.py` L57–L58][c-updater-index]).
  - It has **289 entries**, 19 of them deprecated.
  - By category: GUI 173, Metadata Source 55, Editor 12, Device 5, File Type 4, Store 4, Metadata Reader 4, Conversion Input 4, Library Closed 3, Conversion Output 3, Metadata Writer 1, none 2.
  - It has no Catalog or AI-provider entries, and no download counts.
  - Its SHA-256 and those of the stats pages are in [`../evidence/2026-11-28-plugin-index-sha256.txt`](../evidence/2026-11-28-plugin-index-sha256.txt).
- **The counts** come from the server's `stats.html`.
  - calibre's mirror script builds them by counting `GET /<id>.zip` lines in the nginx logs ([`setup/plugins_mirror.py` L600–L629][c-mirror-stats]).
  - So they are **cumulative downloads, upgrades included, not installs**. When counting started is UNVERIFIED.
  - A second stats page, on `plugins.calibre-ebook.com`, gives different numbers. How the two hosts relate is UNVERIFIED. The ranking uses the updater's host.
  - Ranking by the other host gives the same headline figures to within 0.2 points.
  - The per-tier shares are materially the same on both hosts:
    - updater's host: 0.82 / 5.72 / 19.99%, of 347,125 downloads;
    - `plugins.calibre-ebook.com`: 0.81 / 5.58 / 19.65%, of 437,469 downloads.
  - Both rankings use the same two exclusions.
- **The top 32**, with authors, zip URLs and forum threads: [`../evidence/2026-11-28-plugin-top32.md`](../evidence/2026-11-28-plugin-top32.md). The first three are KFX Input (99,581), KFX Output (39,484) and Find Duplicates (9,540).
- **Excluded, for legal concerns:** DeACSM and LCPL Input. They were not downloaded or researched.

### 2.2 The sample

- **What was scanned:** 61 zips, each with its SHA-256 recorded ([evidence](../evidence/2026-11-28-plugin-zips-sha256.txt)). That is the top 50 plus 11 lower-ranked plugins, added to cover File Type, Store, Library Closed, Device, Conversion and AI-themed plugins.
- **The full per-plugin table:** [`../evidence/2026-11-28-plugin-import-scan.md`](../evidence/2026-11-28-plugin-import-scan.md). It lists base classes, `calibre.*` imports, third-party imports, the minimum calibre version and import-name files.

| Top 50 (347,125 downloads) | Plugins | Share of downloads |
|---|---|---|
| import `calibre.gui2` or Qt anywhere in the zip | 46 | 95.0% |
| GUI or Editor category (InterfaceAction / EditBookTool: Qt by nature) | 35 | 43.9% |
| import `calibre.db` / `calibre.library` anywhere | 13 | 17.2% |
| headless type, and the hook path is free of gui2/Qt at import time[^qt] | **9** | **21.8%** |
| headless type, but the hook path imports gui2/Qt (KFX Input, Goodreads, Barnes & Noble, Goodreads More Tags) | 4 | 32.6% |
| Python-2-only (ANOBII, Read MP3 AudioBook metadata) | 2 | 1.7% |

**The nine:** KFX Output, KePub Output, Kindle hi-res covers, KoboTouchExtended, Amazon.com Multiple Countries, KePub Input, KePub Metadata Reader, KePub Metadata Writer and Douban Books.

**Share of the top 50's downloads by tier (§10 Q-C):**

| Tier | Plugins from the nine | Share |
|---|---|---|
| (1) FileType + MetadataWriter | KePub Metadata Writer (2,855) | 0.8% |
| (2) + MetadataReader, Source | + KePub Metadata Reader (3,083), Kindle hi-res covers (6,385), Amazon.com Multiple Countries (5,129), Douban Books (2,404) | 5.7% |
| (3) + conversion | + KFX Output (39,484), KePub Output (6,975), KePub Input (3,066) | 20.0%[^qt] |
| never | KoboTouchExtended (6,215): a device driver, which doesn't fit (§1) | – |

- **KFX Output's metadata writer can't count toward tier (1) as it stands.** Its zip's loaded class is the `OutputFormatPlugin`. It registers its `MetadataWriterPlugin` through calibre's private `customize.ui._initialized_plugins`.
- **KFX Input is the only top-50 plugin with a `FileTypePlugin` class, and its hook path needs Qt.**

How "free of Qt at import time" was checked:
1. **Plugin side.** A module-level import closure ran from each plugin's `__init__.py` through its own modules. Lazy imports inside the plugin were found by grep, and checked by hand where they import gui2 or Qt directly.
2. **calibre side.** Every `calibre.*` and `polyglot.*` module that a plugin imports anywhere outside its settings-UI files, lazy imports included, was used as a seed. Each seed's module-level import closure was followed through calibre's `src/` at v9.6.0.
3. **The test.** Did any chain reach `calibre.gui2*` or `qt.*`? That covers the 25 non-GUI calibre modules that import `qt.core` at top level (§3.2).
4. **Result.** Only KFX Output reaches Qt, through `calibre.utils.img` → `qt.core`. Without that seed it is clean too.
5. **Fixtures.** The two fixtures from §8 that are pinned on GitHub, metaguide and fugary's douban, are clean under the same check.

**Lazy imports still need Qt on some hook paths:**
- KFX Output's JXR-to-TIFF step imports `calibre.utils.img`.
- calibre's KoboTouch driver imports `calibre.utils.img` inside its cover-upload code ([`kobo/driver.py` L1062][c-kobo-1062], [L2911][c-kobo-2911]). KoboTouchExtended subclasses that driver.

calibre's own function-level imports were not followed (UNVERIFIED). The per-tier shares below are therefore upper bounds.

### 2.3 Other findings

- **Qt bindings.** calibre maps `PyQt5.*` imports to its `qt.core` shim "for third party plugin compat" ([`constants.py` L213–L217][c-pyqt5-shim]). `PyQt4` is not mapped. APNX Generator imports it unguarded.
- **Subclassing built-ins.** Plugins subclass calibre's own plugins: `Amazon`, `EPUBMetadataReader`/`Writer`, `EPUBInput`, `TXTOutput`, `KOBOTOUCH`, `USBMS`. Importing `calibre.customize.builtins` alone pulls in 198 modules.
- **`six`.** 20 of the top 50 import `six`. calibre pins `six == 1.17.0` ([`pyproject.toml` L9][c-pyproject-9]) although its own source never imports it.
- **Settings UIs.** Most headless plugins import Qt only inside `config_widget`. A host without Qt can load them but can't show their settings. Their stored settings still work (§4.2).

### 2.4 Tiers

The calibre module counts are static, module-level lower bounds over calibre's `src/` (1,448 `.py` files, 465 of them under `gui2/`).

| Tier | Adds | calibre modules | Extensions | Third-party | Qt |
|---|---|---|---|---|---|
| T1a | Metadata Source | 32 | `icu`, `speedup`, `translator` | bs4, tzlocal. Plugins add lxml, six, html5-parser, and mechanize through `browser()` | no |
| T1b | + FileType, Metadata Reader/Writer (built-in subclasses) | 215 | + `speedup` submodules | + lxml, mechanize, regex | no |
| T2 | + conversion, device drivers | 223 | + `fast_html_entities` | + css-parser, html5-parser | no at import. Lazily for covers and JXR (§2.2) |
| T2b | + `LibraryClosed`, db users | 261 | + more `speedup` | + apsw, xxhash | no |
| T3 | + GUI, editor, store, settings widgets | effectively all | + Qt-linked extensions | PyQt6 + Qt 6 | **yes** |

**T1a can't use calibre's own loader.** `customize/ui.py`, which holds `add_plugin` and the config, imports `customize.builtins` at module level ([`ui.py` L13–L38][c-ui-imports]). A T1a host would have to call `customize.zipplugin`'s finder directly. So **T1b is the practical floor**.

## 3. Shipping calibre's Python

### 3.1 calibre's packages and resources

- **Source sizes at v9.6.0.** `src/calibre` is 25 MB, 17 MB without `gui2`. Beside it are `polyglot`, `tinycss`, `css_selectors`, the `qt` shim, and the vendored `odf`.
- **Installed in 9.17.0** (nixpkgs): `lib/calibre/calibre` is 35 MB including 7.3 MB of extensions, and `share/calibre` (resources) is 49 MB. The whole store path is 81.6 MiB.
- **Bootstrap.** calibre finds its extensions and resources through `sys.extensions_location` and `sys.resources_location` ([`constants.py` L179][c-pluginsloc], [`utils/resources.py` L21][c-resources-21]).
  - Its frozen launcher sets both ([`bypy/run-python.h` L74–L75][c-runpython]).
  - A source install sets them from `CALIBRE_EXTENSIONS_PATH` and `CALIBRE_RESOURCES_PATH` ([`setup/install.py` L30–L31][c-install-30]).
  - A host must set both before its first `import calibre`.

### 3.2 Compiled extensions (`calibre_extensions`)

[`setup/extensions.json`][c-extjson] lists 37 extensions, 31 of them on Linux. Only four link Qt: `imageops`, `pictureflow`, `progress_indicator` and `rcc_backend`. The rest are plain C or C++ against libpython 3.14:
- `speedup`, `icu`, `matcher`, `sqlite_extension`, `html_as_json`, `fast_html_entities`, `fast_css_transform`, `tokenizer`, `translator`, `unicode_names`;
- the format decoders `lzx`, `msdes`, `cPalmdoc`, `bzzdec`;
- `podofo`, `uchardet`, `hunspell`, `hyphen`, `freetype`, `certgen`, `ffmpeg`, `piper`, `libusb`, `libmtp`;
- `sqlite_custom`, plus the editor-only `html_syntax_highlighter` and `_patiencediff_c`.

**Qt reaches non-GUI code through images.**
- `calibre/utils/img.py` imports `QImage` and friends at module level ([L14][c-img-14]), and uses `imageops`, which links QtWidgets.
- Of the `.py` files outside `gui2/`, 25 import `qt.core` at top level and 47 import it somewhere. The 25 include cover rendering, PDF output, rasterising, the scrapers and `devices/kobo/kobotouch_config.py`.
- A Qt-free tier fails on those paths. calibre ships a headless Qt platform plugin, `libheadless`, but builds it only for Linux and macOS: "Don't have headless operation on these platforms" on Windows ([`setup/build.py` L623–L626][c-build-headless]). So a QtCore + QtGui tier can run without a display there (inference). How it would do so on Windows is UNVERIFIED.

**ABI.**
- calibre requires `>=3.14` ([`pyproject.toml` L5][c-pyproject-5]) and bundles CPython 3.14.2 ([`bypy/sources.json` L196][c-sources-196]). nixpkgs builds it with `python314Packages` ([`package.nix` L43][n-cal-43]), which is 3.14.10 ([`python/default.nix` L19–L27][n-py314]).
- No calibre source defines `Py_LIMITED_API`, so every extension is tied to CPython 3.14. A 3.15 interpreter means rebuilding all of them.
- calibre builds them with MSVC on Windows ([`setup/build_environment.py` L42–L43][c-vcvars]).

### 3.3 Licenses (D-01/D-01a)

Compatibility is judged against the FSF license list ([fsf]).

**Rows that need action:**

| Component | Version at v9.6.0 | License | GPL-3.0 | Action |
|---|---|---|---|---|
| **unrar** (`libunrar`, via `unrardll`) | 7.2.2 ([`sources.json` L101][c-sources-101]) | unRAR freeware license. The code "cannot be used to … re-create RAR compression algorithm" (`license.txt` in `unrarsrc-7.2.2.tar.gz`, whose SHA-256 matches calibre's pin) | **incompatible**: a further restriction, and not on the FSF list | **Exclude.** nixpkgs already does (`unrarSupport ? false`, [L40][n-cal-40]). Costs RAR/CBR |
| **regex** | 2025.11.3 ([`pyproject.toml` L26][c-pyproject-26]) | [`LICENSE.txt`][u-regex]: derived from CPython's `re`, "licensed under CNRI's Python 1.6 license", with additions under Apache-2.0 | **unclear.** FSF calls the Python 1.6b1–2.1 licenses incompatible and 2.0.1+ compatible ([fsf] `#PythonOld`, `#Python`) | Legal read (Q-F) |
| **Qt 6** (T3 / QtGui tiers only) | 6.10.1 ([`sources.json` L545–L628][c-sources-qt]) | LGPL-3.0 / GPL. `qtbase/LICENSES` also holds BSD-4-Clause, IPL-1.0 and SPL-1.0 texts | LGPL-3.0 is compatible. Which compiled files carry the other three is UNVERIFIED | Audit before shipping Qt |
| **PyQt6** (Qt tiers only) | 6.10.0 ([`pyproject.toml` L53][c-pyproject-52]) | GPL-3.0-only (PyPI) | compatible | – |
| **nixpkgs-only extras** | – | `faust-cchardet` MPL-1.1 ([`package.nix` L147][n-cal-147]). `mbrola-voices` (645 MiB, via espeak-ng), AGPL-3.0+ (nixpkgs) | MPL-1.1-only is incompatible. calibre itself never imports `cchardet` | Don't copy either from the nixpkgs closure |

**Compatible, for the recommended tier** (upstream file unless marked):

| Component | Version | License | FSF |
|---|---|---|---|
| calibre | 9.6.0 | GPL-3.0-only ([`pyproject.toml` L6][c-pyproject-6]). nixpkgs says `gpl3Plus` ([L336][n-cal-336]), which is wrong | – |
| CPython | 3.14 | PSF stack | `#Python` |
| python-build-standalone parts ([`pythonbuild/downloads.json`][pbs-downloads]; libedit and `_gdbm`: [running.md L352–L371][pbs-licenses]) | 20261124 | OpenSSL Apache-2.0, SQLite public domain, libffi/expat MIT, xz 0BSD, zlib, mpdecimal BSD-2, libedit BSD-3, ncurses X11, Berkeley DB 6.0.19 Sleepycat. bzip2 and Tcl/Tk are not on the FSF list (UNVERIFIED). PBS builds against libedit, not readline, and disables `_gdbm` | `#apache2`, `#PublicDomain`, `#Expat`, `#Zero-BSD`, `#ZLib`, `#FreeBSD`, `#ModifiedBSD`, `#X11License`, `#BerkeleyDB` |
| lxml | 6.0.2 | BSD-3 ([`LICENSE.txt`][u-lxml]) | `#ModifiedBSD` |
| libxml2 / libxslt | 2.15.1 / 1.1.45 | MIT-style ([libxml2 `Copyright`][u-libxml2], [libxslt `Copyright`][u-libxslt]) | `#Expat` |
| html5-parser | 0.4.12 | Apache-2.0 ([`LICENSE`][u-html5parser]) | `#apache2` |
| css-parser | 1.0.10 | LGPL-3.0 ([`COPYING.LESSER`][u-cssparser]) | `#LGPL` |
| ICU | 78.1 | Unicode-3.0 ([`LICENSE`][u-icu]) | `#Unicodev3` |
| mechanize | 0.4.10 | BSD-3 ([`LICENSE`][u-mechanize]) | `#ModifiedBSD` |
| beautifulsoup4 / soupsieve | 4.14.3 / 2.8 | MIT ([PyPI][u-bs4], [`LICENSE.md`][u-soupsieve]) | `#Expat` |
| six / tzlocal | 1.17.0 / 5.3.1 | MIT ([six][u-six], [tzlocal][u-tzlocal]) | `#Expat` |
| python-dateutil | 2.9.0 | Apache-2.0 and BSD-3 ([`LICENSE`][u-dateutil]) | `#apache2`, `#ModifiedBSD` |
| apsw / SQLite | 3.51.1.0 | zlib-style ([`LICENSE`][u-apsw]) / public domain | `#ZLib` |
| msgpack | 1.1.2 | Apache-2.0 ([`COPYING`][u-msgpack]) | `#apache2` |
| chardet | 5.2.0 | LGPL-2.1 ([`LICENSE`][u-chardet]) | `#LGPLv2.1` |
| xxhash | 3.6.0 | BSD-2 ([`LICENSE`][u-xxhash]) | `#FreeBSD` |
| hunspell, uchardet | 1.7.2, 0.0.8 | MPL-1.1/GPL-2.0/LGPL-2.1 tri-license ([hunspell][u-hunspell], [uchardet][u-uchardet]) | through the GPL/LGPL option |
| podofo | 0.10.5 | LGPL-2 ([`COPYING`][u-podofo]) | `#LGPLv2.1` (or later) |
| pyo3 (only if in-process) | 0.30.1 | MIT OR Apache-2.0 ([pyo3 `Cargo.toml` L211][pyo3-license]) | `#Expat`, `#apache2` |

**The bundle is GPL-3.0-only.** calibre and PyQt6 are GPL-3.0-only, so the combined work can't take D-01's "or later" option (D-01a). The rest of the dependency list is in the researcher notes and isn't repeated here. It includes ffmpeg, piper/onnxruntime, libmtp and the image libraries, all compatible. Their license rows lean more on nixpkgs metadata (UNVERIFIED upstream).

### 3.4 Sizes (estimates)

All figures are **estimates**: nix store sizes, unstripped, with headers, docs and `__pycache__` included. A relocatable bundle would be smaller.

| Tier | How it was measured | Size |
|---|---|---|
| Headless, strict: CPython, lxml, html5-parser, css-parser, ICU, calibre without `gui2` or Qt extensions | `nix path-info -rs` union, 299.5 MiB + 72 MiB | ~372 MiB |
| Headless, practical: adds hunspell, podofo, apsw, Pillow, regex, OpenSSL, mechanize, bs4, six, … | 438.9 + 72 MiB, then minus the stdlib tests (47) and nixpkgs' chardet 6 (35) | **~430–510 MiB** |
| QtCore + QtGui (covers, JXR) | 796.5 + PyQt6 31.5 + calibre 81.6 MiB. nixpkgs `qtbase` also pulls gtk3 and systemd. A bypy-style build would be smaller (not measured) | ~910 MiB |
| Everything | full closure 3,034 MiB, minus `mbrola-voices` (645) and `openvino` (165) | ~2.0–2.2 GiB |

For scale, a python-build-standalone 3.14.10 `install_only_stripped` download is 36.9 MB (Linux x86_64), 27.0 MB (macOS arm64) and 23.7 MB (Windows x86_64) ([release 20261124][pbs-release]).

## 4. Loading, configuration and the install warning

### 4.1 The zip loader

- **The finder.** `customize/zipplugin.py` installs a `sys.meta_path` finder for the `calibre_plugins.*` namespace ([L261–L304][c-zip-findspec], [L411][c-zip-metapath]).
- **The import name.** A zip names its import name with a file `plugin-import-name-<name>.txt`. The name must start with a letter: the check is `re.match` of `[a-zA-Z][_0-9a-zA-Z]*`, anchored only at the start ([L266][c-zip-pat], [L348–L366][c-zip-locate]). The manual says the file should be empty, but the loader doesn't check. Without one, the plugin gets a `dummyN` name.
- **Loading imports the package.**
  - `load()` imports `calibre_plugins.<name>` and collects the `Plugin` subclasses in it. If there are several, it takes the one whose module is shallowest ([L306–L329][c-zip-load]).
  - It rejects plugins whose `minimum_calibre_version` is newer than the running calibre ([L333][c-zip-minver]), or whose `supported_platforms` don't include this platform ([L338][c-zip-platform]).
  - **So a host has to report a real calibre version, and loading runs the plugin's top-level code.**
- **Injected names.** Each plugin module gets `get_resources`, `get_icons` and `load_translations` injected ([L216–L219][c-zip-exec]). `get_icons` imports `QIcon` lazily ([L62][c-zip-qicon]).
- **Errors.** calibre's own hook runners catch exceptions and print tracebacks to stderr ([`ui.py` L222–L246][c-ui-run]).

### 4.2 Install flow and configuration

- **`add_plugin`** ([`ui.py` L572–L590][c-ui-addplugin]):
  1. loads the zip, which runs its code;
  2. refuses name clashes with built-in or system plugins;
  3. calls the plugin's `initialize()`;
  4. only then copies the zip to `plugin_dir/<name>.zip` and records it in the config.
- **Importing `calibre.customize.ui` initialises every installed plugin.**
  - The module calls `initialize_plugins()` at import ([L881][c-ui-init-call]).
  - That loads each installed zip and calls its `initialize()` ([L841–L868][c-ui-init-loop]), skipping a hard-coded blacklist ([L832–L834][c-ui-blacklist]).
  - **So a host that reuses calibre's dispatch runs the top-level code of every installed plugin each time it starts**, not only when that plugin's hook fires (Q-D).
- **Where things live:**
  - `plugin_dir` is `config_dir/plugins` ([`config_base.py` L20][c-plugindir]), created with mode 0700 ([L123–L125][c-makeconfig]).
  - The list of installed, disabled and enabled plugins, and each plugin's customization string, live in `customize.py.json` ([`ui.py` L62–L70][c-ui-config], [`config_base.py` L405–L406][c-config-path]).
  - Plugin preferences use `JSONConfig` ([`utils/config.py` L410–L412][c-jsonconfig]), whose paths are relative to `config_dir` ([L309–L318][c-xmlconfig]). The manual's example is `JSONConfig('plugins/interface_demo')` ([`config.py` L18][c-demo-config]), which becomes `<config_dir>/plugins/interface_demo.json` next to the zips.

### 4.3 The warning (D-13)

calibre shows the same question dialog from both GUI install paths, the Preferences "Load plugin from file" ([`gui2/preferences/plugins.py` L321–L325][c-warn-prefs]) and the plugin updater ([`plugin_updater.py` L867–L871][c-warn-updater]):

> Installing plugins is a **security risk**. Plugins can contain a virus/malware. Only install it if you got it from a trusted source. Are you sure you want to proceed?

- **9.17.0** has the same text, reformatted ([`plugins.py` L314–L325][c917-warn-prefs], [`plugin_updater.py` L918–L928][c917-warn-updater]). The 9.17.0 tag commit's copies of these files, and of `customize/{__init__,ui,zipplugin}.py`, `constants.py` and `config_base.py`, are byte-identical to the nixpkgs store copies.
- **It's GUI-only.** `calibre-customize -a` calls `add_plugin` with no prompt ([`ui.py` L942–L944][c-ui-main]).
- **It comes before any plugin code runs.** In both GUI paths the dialog precedes `add_plugin`, which runs the plugin's code on load.
- **What D-13 assumed is right.** calibre does warn, at install time, and only in the GUI.

## 5. Embedding CPython

### 5.1 pyo3

- **Release.** pyo3 0.30.1 (2026-10-14) is MIT OR Apache-2.0 ([`Cargo.toml` L211][pyo3-license]). It supports CPython 3.9–3.15 ([`pyo3-ffi/build.rs` L39–L42][pyo3-versions]), which covers 3.14.
- **Initialisation.**
  - `Python::initialize` runs `Py_InitializeEx(0)` once, then releases the GIL ([`interpreter_lifecycle.rs` L11–L23][pyo3-init]). Signal handling is off.
  - The thread that calls it becomes CPython's "main thread" ([`marker.rs` L452–L475][pyo3-marker-init]).
  - `Python::attach` creates a thread state for any thread that lacks one ([L380–L414][pyo3-attach]).
- **Linking.**
  - A shared libpython is the normal case: ship it, and set the library path ([building-and-distribution.md L329–L347][pyo3-embed]).
  - Static embedding has no first-class support and is "almost never done" on Windows (L357–L366).
  - From 0.29, Windows builds need no import library ([migration.md L187–L195][pyo3-rawdylib]).
- **Cross builds.** The build reads `PYO3_CONFIG_FILE`, which must be an absolute path, or the `PYO3_CROSS_*` variables ([`impl_.rs` L654–L661][pyo3-cfgabs], [building-and-distribution.md L84][pyo3-cfgfile], [L403–L416][pyo3-cross]).
- **No sub-interpreters.** pyo3 doesn't support them: issues [#576][pyo3-576] and [#3451][pyo3-3451] are open. They wouldn't help anyway: CPython says the insulation between them "isn't perfect" ([`init.rst` L1998–L2007][cpy-subinterp]).

### 5.2 python-build-standalone (PBS)

- **What it is.** "Self-contained, portable … can be installed into any path", for Linux, macOS and Windows ([README L7–L24][pbs-readme]). Its own tooling is MPL-2.0 ([LICENSE][pbs-license]).
- **Windows builds are MSVC only** ([running.md L60–L180][pbs-targets]).
- **Fully static musl builds can't load C extensions** ([L322–L327][pbs-musl]), which rules out lxml and calibre's extensions there. Dynamically linked musl builds need musl on the host.
- **Licensing.** The component licenses are in §3.3. PBS avoids readline and GDBM to stay clear of the GPL ([running.md L352–L371][pbs-licenses]). That doesn't matter for a GPL-3.0 bundle (inference).
- **Finding the stdlib.** How a relocated PBS finds its stdlib when the embedding program isn't `python` (`PyConfig.home`) is UNVERIFIED. pyo3's `initialize` sets no home path.

### 5.3 nix

- **No package.** nixpkgs at the pinned rev has no python-build-standalone package. That comes from directory listings, not an exhaustive search.
- **Pinning works.** A release tarball pins like any other fixed-output `fetchurl` ([`fetchurl/default.nix` L168–L175][n-fetchurl]).
- **Running it inside the sandbox needs patchelf.** nixpkgs' `xla` package documents that PBS Linux binaries hard-code `/lib64/ld-linux-x86-64.so.2` ([`xla/package.nix` L177–L193][n-xla]). A hand-written `PYO3_CONFIG_FILE` avoids running it at build time (inference).
- **nixpkgs' own CPython** builds for Windows only with MinGW ([`cpython/default.nix` L436–L455][n-cpy-mingw]). calibre's Windows extensions are MSVC builds (§3.2). Whether the two ABIs can mix is UNVERIFIED (Q-A).

### 5.4 Threading under D-17

- **GIL rules.** Only the thread holding the GIL may touch Python objects. Threads Python didn't create must register a thread state ([`init.rst` L946–L951, L1037–L1064][cpy-gil]).
- **Signals.** Python signal handlers run only on the main thread, and "a long-running calculation implemented purely in C … may run uninterrupted for an arbitrary amount of time" ([`signal.rst` L36–L69][cpy-signal]).
- **No safe kill.**
  - `PyThreadState_SetAsyncExc` must be called from C ([`init.rst` L1666–L1675][cpy-asyncexc]). `pyo3::ffi` exposes it ([`pystate.rs` L62][pyo3-asyncexc]), so a Rust host could call it.
  - Like signals, it is checked between bytecodes (inference). It can interrupt pure-Python plugin code, but a plugin can catch it.
  - **A long C call (lxml, regex) or a blocked system call can't be stopped from outside.**
- **`blocking::unblock`.**
  - It runs a closure on a pool of up to 500 threads ([`blocking` `lib.rs` L11–L17][blocking-max], [L393–L422][blocking]).
  - Dropping the returned task doesn't stop a closure that has already started (inference). A timeout frees the executor, not the pool thread or the GIL.
  - Each call may land on a different thread, so a plugin's thread-local state doesn't persist between calls.
- **What each option means for D-17** (inference):
  - **In-process.** A dedicated interpreter thread fed by a channel keeps one thread identity and keeps Python off the executor. It is a long-lived thread, not D-17's "awaited one-shot offload", so it needs June's ruling.
  - **Subprocess.** There's no Python in calibre-files' process.
    - `async-process` reaps children with a driver future that can run on the `LocalExecutor` itself. Otherwise it lazily spawns a background thread named "async-process" ([`async-process` `lib.rs` L7–L13][asyncproc-thread], [L684–L691][asyncproc]).
    - On Windows, child stdio goes through `blocking::Unblock` ([L176–L181][asyncproc-unblock]), which holds a pool thread for each open pipe.
    - A localhost socket served by `async-io` would avoid that (inference, UNVERIFIED on Windows).

## 6. The app data folder (D-13)

| | Standard location | calibre ([`constants.py` L376–L405][c-configdir]) |
|---|---|---|
| Windows | `FOLDERID_RoamingAppData` = `%APPDATA%` and `FOLDERID_LocalAppData` = `%LOCALAPPDATA%` ([KNOWNFOLDERID][ms-knownfolder]). The CSIDL docs describe `CSIDL_APPDATA` as "a common repository for application-specific data" and `CSIDL_LOCAL_APPDATA` as being "for local (nonroaming) applications" ([CSIDL][ms-csidl]) | `%APPDATA%\calibre`, cache in `%LOCALAPPDATA%\calibre-cache` ([L127–L149][c-cachedir]) |
| macOS | `~/Library/Application Support/<bundle id>` for app data. Apple says apps should not create files in `Preferences` themselves, only through `NSUserDefaults` ([File System Programming Guide][apple-fspg], archived, updated 2018-04-09) | `~/Library/Preferences/calibre`, against that guidance |
| Linux | `$XDG_CONFIG_HOME` (`~/.config`), `$XDG_DATA_HOME` (`~/.local/share`), `$XDG_STATE_HOME`, `$XDG_CACHE_HOME` ([XDG Base Directory 0.8][xdg]) | `$XDG_CONFIG_HOME/calibre` |

- **Overrides.** `CALIBRE_CONFIG_DIRECTORY` beats all of these ([L378–L380][c-configdir]).
- **Portable mode.** The Windows launcher sets it to `<app dir>\Calibre Settings` ([`portable.cpp` L177–L182, L222][c-portable]).
- **Proposal** (Q-E):
  - Give calibre-files its own per-user root: `%APPDATA%\calibre-files`, `~/Library/Application Support/<bundle id>` and `$XDG_DATA_HOME/calibre-files`. Put installed plugin zips and plugin preferences in a `calibre/` subfolder.
  - Start the host with `CALIBRE_CONFIG_DIRECTORY` pointing there. Plugins' `JSONConfig('plugins/X')` files then land under calibre-files' folder, **never in the user's real calibre config**.
  - The `directories` crate maps these per OS. It is MIT OR Apache-2.0: `Cargo.toml` L31 plus `LICENSE-MIT` and `LICENSE-APACHE` inside the published crate ([`directories-6.0.0.crate`][dirs-crate], SHA-256 `16f5094c…7fe7d`). The crate's recorded source commit, `7ff1b6d`, is not on GitHub.

## 7. Isolation

### 7.1 Comparison

| | In-process (pyo3) | Subprocess host |
|---|---|---|
| A crash in a C extension | takes down calibre-files (inference) | kills only the host. calibre-files reports a typed error |
| Time limits | only pure-Python code can be interrupted, through an async exception; long C calls can't be (§5.4) | kill on deadline: `SIGKILL`, `TerminateJobObject` / `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` ([Job Objects][ms-jobs]) |
| Memory limits | none per plugin | Windows job `ProcessMemoryLimit` ([JOBOBJECT_EXTENDED_LIMIT_INFORMATION][ms-joblimit]). Linux `RLIMIT_AS` ([setrlimit(2)][man-setrlimit]). macOS enforcement of `RLIMIT_AS` is UNVERIFIED |
| Startup | once per process | once per host start. Kept warm across a send (§7.3) |
| D-17 fit | needs a long-lived interpreter thread (June's ruling) | no Python thread. Reaper on the executor. Windows pipes need pool threads, or a socket instead (§5.4) |
| D-12 | Python objects cross into Rust through pyo3 types | every message is a typed, serialised model on both sides |
| Build coupling | links libpython. MSVC Python vs D-05's mingw-cross Windows build (Q-A) | the host is a separate program, so the Rust binary's toolchain doesn't matter to it (inference) |

### 7.2 OS sandboxing

The goal here is robustness, not security (D-13).
- **Windows:** AppContainer ([doc][ms-appcontainer]) and restricted tokens ([doc][ms-restricted]). Ordinary applications can create restricted processes with `CreateProcessAsUser`.
- **macOS:** App Sandbox is an entitlement on the whole app ([doc][apple-sandbox]). `sandbox_init` and `sandbox-exec` are deprecated; an Apple engineer said so on the developer forums ([thread 777509][apple-forum]). That makes them UNVERIFIED as official documentation.
- **Linux:** Landlock lets unprivileged processes restrict themselves, from Linux 5.13 ([kernel docs][landlock]). seccomp needs `no_new_privs` or `CAP_SYS_ADMIN` ([seccomp(2)][man-seccomp]). bubblewrap is an external binary and "not a complete, ready-made sandbox" ([README L41–L56][bwrap]).
- **Inference:** nothing is uniform across the three OSes. Job objects and rlimits give time and memory limits, and are realistic everywhere except macOS memory. Anything beyond that is per-OS hardening.

### 7.3 Startup cost (local, unpinned, indicative only)

These were measured on WSL2 Linux, x86_64, with python-build-standalone CPython **3.14.8** and lxml **6.2.0** from PyPI. calibre pins lxml 6.0.2. Each figure is the median of 30 warm runs.

| Command | Median |
|---|---|
| `python -I -c pass` | 14.4 ms |
| `python -I -S -c pass` | 8.1 ms |
| `import lxml.etree` | 42.6 ms |

Windows and macOS were not measured, and importing calibre plus a plugin was not measured. No recommendation rests on these numbers.

### 7.4 Traces (D-19)

Inference, a proposal:
- The host decodes each request and encodes each reply and `Trace` record as frozen msgspec models (D-12).
- Plugin stdout and stderr, where calibre's runners print tracebacks (§4.1), are captured as typed `PluginOutput` traces, sanitised like other untrusted text (#5 Q5), and forwarded to `tracing` at debug level.
- Host lifecycle events go to info: start, plugin loaded, plugin failed, deadline hit, host killed.

## 8. Test fixtures (D-02)

| Role | Plugin and pin | License | Headless hook | Offline test |
|---|---|---|---|---|
| FileType | intellireading "metaguide" FileType, [`hugobatista/intellireading-calibre-plugins@1b74725`][fx-metaguide], `metaguide_filetypeplugin/` | GPL-3.0 ([LICENSE][fx-metaguide-lic]; `__license__ = "GPL v3"`) | yes: no gui2/Qt in its module-level closure. Needs `regex` (license unclear, §3.3), lxml and `JSONConfig` | EPUB → EPUB. Its preferences default to off, so the test sets them or calls `run()` directly |
| FileType smoke | calibre manual's `HelloWorld` ([`helloworld/__init__.py`][fx-hello]) | GPL v3 ([L5][fx-hello]) | yes, but it sets only `on_postprocess`, so calibre's import dispatch never runs it | sets the publisher to "Hello World". The test calls `run()` directly. A manual example, not a distributed plugin |
| MetadataSource | `NewDoubanBooks`, [`fugary/calibre-douban@deea474`][fx-douban] | Apache-2.0 ([LICENSE][fx-douban-lic]), compatible ([fsf] `#apache2`) | yes: no gui2/Qt anywhere | `identify` needs the network. `DoubanBookHtmlParser.parse_book(url, html)` parses saved HTML offline |
| MetadataSource, index-listed | Kindle hi-res covers, [`lbschenkel/calibre-amazon-hires-covers@0817db2`][fx-hires] | GPL-3.0 ([LICENSE.md][fx-hires-lic]) | yes. Imports `six` | cover-only, and fetching and parsing are interleaved, so a test needs a stub `browser()` |

- **Index status.** Neither primary pick is in calibre's plugin index:
  - The index's "Douban Books" is a different codebase.
  - The index lists metaguide's author only for a GUI plugin and a Kobo driver.
  - The Kindle hi-res covers `__init__.py` at that commit is byte-identical to the index zip (rank 12). It is the option to choose if fixtures must be index-listed.
- **Rejected:**
  - GetFileName and Extract RIS Citations: gui2 on the hook path.
  - Goodreads and Barnes & Noble: gui2 on the `identify` path.
  - azw6-image-merge: imports `imghdr`, which was removed in Python 3.13.
  - kobo-driver: archived upstream.
- **Legal concerns:** DeACSM and LCPL Input were excluded (§2.1).

## 9. Recommendation

**Architecture: a long-lived subprocess plugin host.**
- **What it is:** a relocatable CPython 3.14 (python-build-standalone), calibre's Python packages without `gui2`, calibre's non-Qt `calibre_extensions`, and the T1b/T2 third-party set. No unrar.
- **Bootstrap:** it sets `sys.extensions_location`, `sys.resources_location` and `CALIBRE_CONFIG_DIRECTORY` (§3.1, §6) and reports calibre's version (§4.1).
- **Reuse:** it uses calibre's own `zipplugin` loader and `customize.ui` dispatch unchanged.
- **Typed boundary:** Requests and replies are typed messages over the host's stdio or a localhost socket: msgspec models on the host side, serde types in Rust (D-12).
- **Supervision:** calibre-files starts the host, applies a deadline to every call, and kills the host on timeout or crash. The result is a typed error, never a hang.

**Timing: plugins never run inside the protocol.**
- Every plugin call happens in a **prepare step**, before the listener or discovery responder opens (#5 Q7):
  - the FileType `run` on each chosen file;
  - MetadataReader, if enabled;
  - MetadataWriter on the copy to be sent.
- KOReader's 1 s window (doc 01) then contains only calibre-files' own code.
- Whatever a plugin returns (a file path, `Metadata`) is **untrusted input** that goes through calibre-files' own parse-don't-validate constructors (D-11, #5 Q3). `lpath`s are still generated by calibre-files.

**Tier, in order:**
1. FileType `run` and MetadataWriter, headless, with no Qt.
2. MetadataReader.
3. Source, with a UI to accept results.
4. Conversion, and QtCore/QtGui for covers and JXR images, only if June wants them.

**Tier (1) alone serves almost no popular plugin.**
- It covers 0.8% of top-50 downloads, which is only KePub Metadata Writer.
- The only top-50 plugin with a FileType class, KFX Input, needs Qt (§2.2).

**Why it still comes first** (inference):
- These are the hooks that sit directly on calibre-files' flow: a chosen file, and the copy about to be sent.
- It is the smallest bundle that proves the host, the typed boundary, the bundling and the licensing end to end, using the pinned fixtures (§8).

**Where the users are:**
- Tier (2) is where the first real users would come from (5.7%).
- Most of the measured demand is conversion, (3) at 20.0%. KFX Output alone is 11.4 points of it.

So the order is a recommendation for building, not a claim about what users want. Q-C is June's.

The GUI, editor, store and library plugins (T3) don't map onto calibre-files.

**Why not in-process:**
- No time limit can be enforced on C-level work.
- A crash takes down the app.
- It needs a long-lived Python thread against D-17.
- It couples the Rust build to an MSVC libpython on Windows.

## 10. Open questions for June

- **Q-A. Where do Windows and macOS builds of `calibre_extensions` come from?** This blocks every tier.
  - (a) **Build calibre's extensions ourselves** on native Windows (MSVC) and macOS runners. Reproducible and auditable, but it's new CI and outside nix (D-05).
  - (b) **Take them from calibre's official release builds**, minus unrar. They're the same GPL code, already MSVC-built for calibre's bundled CPython 3.14.2. Whether a python-build-standalone 3.14 can load them is UNVERIFIED. calibre's frozen Python could be shipped instead.
  - (c) **Linux first, from nixpkgs**, and decide the others later.
- **Q-B. Isolation:** a subprocess host (recommended) or in-process pyo3 with a dedicated interpreter thread (a D-17 deviation)?
- **Q-C. Support tier:**
  - (1) FileType + MetadataWriter, about 430–510 MiB;
  - (2) + MetadataReader and Source;
  - (3) + conversion, which in effect ships calibre's conversion engine. It is not fully Qt-free: KFX Output's JXR path needs Qt[^qt];
  - (4) + QtCore/QtGui for covers and JXR, about 910 MiB.

  The trade-off is install size against how many plugins work. As shares of the top 50's downloads: (1) 0.8%, (2) 5.7%, (3) 20.0%. For (4), which Qt-needing plugins would work wasn't measured (§2.2).
- **Q-D. Disclaimer:** when does it appear?
  - At install, before any plugin code runs, like calibre;
  - at first load of a plugin from a path (D-13's CLI or menu route);
  - or both, with one-time acknowledgement stored in the app folder.

  calibre's own CLI shows none (§4.3). If the host reuses calibre's dispatch, every installed plugin's top-level code runs at each host start, not only on install (§4.2). A disclaimer at install time therefore covers every later run.
- **Q-E. Folder:** calibre-files' own per-user folder with a `calibre/` sub-tree (recommended), or reuse the user's existing calibre config directory? Reusing it shares plugins, but writes into calibre's state.
- **Q-F. regex licence:** get a legal reading, or accept the risk as calibre and the major distributions do? Dropping regex breaks the metaguide fixture and every plugin that imports it.
- **Q-G. Plugins' settings UIs:** the headless tier has no Qt.
  - Skip settings UIs and use defaults;
  - edit plugin JSON settings through calibre-files' own UI;
  - or ship Qt (tier 4).

## 11. Not verified

1. Where Windows and macOS `calibre_extensions` builds would come from, and whether official calibre binaries load in a python-build-standalone interpreter (Q-A).
2. Whether MinGW (nixpkgs) and MSVC Python builds can share C extensions.
3. How a relocated python-build-standalone finds its stdlib when embedded.
4. calibre-internal function-level imports on the nine "clean" hook paths (§2.2). The static check followed calibre at module level only, from seeds that included the plugins' own lazy imports.
5. Runtime behaviour of any plugin. Nothing was run.
6. When the download counts start, and how the two stats hosts relate.
7. The regex licence (§3.3). The bzip2 and Tcl/Tk licences are not on the FSF list.
8. Which compiled Qt files carry the BSD-4-Clause, IPL-1.0 and SPL-1.0 texts, and the QtWebEngine audit.
9. Licence rows taken from nixpkgs metadata and not upstream: ffmpeg configure flags, onnxruntime, freetype, pyppmd and friends.
10. macOS enforcement of `RLIMIT_AS`; the `com.apple.security.inherit` semantics; official documentation of `sandbox-exec`'s deprecation.
11. Win32 guidance on Roaming vs Local beyond the CSIDL descriptions.
12. That nixpkgs Python isn't relocatable (inference, with no doc line found).
13. Windows behaviour of an `async-io` localhost socket in place of `Unblock` pipes.
14. Startup timings on Windows and macOS, and for calibre plus a plugin.

## References

[fsf]: https://web.archive.org/web/20261118023556/https://www.gnu.org/licenses/license-list.html
[c-plugin]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/__init__.py#L41
[c-enter]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/__init__.py#L301-L336
[c-douserconfig]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/__init__.py#L148-L156
[c-filetype]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/__init__.py#L351-L466
[c-mdreader]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/__init__.py#L469
[c-mdwriter]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/__init__.py#L502
[c-catalog]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/__init__.py#L535
[c-catalog-run]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/__init__.py#L637
[c-iaction]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/__init__.py#L659-L683
[c-iaction-qobject]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/gui2/actions/__init__.py#L86
[c-prefs]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/__init__.py#L686
[c-store]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/__init__.py#L745
[c-editbook]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/__init__.py#L795-L800
[c-tool]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/gui2/tweak_book/plugin.py#L19
[c-libclosed]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/__init__.py#L803-L824
[c-ai]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/__init__.py#L826
[c-input]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/conversion.py#L127
[c-input-convert]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/conversion.py#L197
[c-output]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/conversion.py#L273
[c-output-convert]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/conversion.py#L318
[c-inprof]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/profiles.py#L40
[c-outprof]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/profiles.py#L238
[c-devplugin]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/devices/interface.py#L40
[c-dev-open]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/devices/interface.py#L295
[c-dev-upload]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/devices/interface.py#L426
[c-source]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/ebooks/metadata/sources/base.py#L186
[c-source-identify]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/ebooks/metadata/sources/base.py#L545
[c-source-cover]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/ebooks/metadata/sources/base.py#L586
[c-source-browser]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/ebooks/metadata/sources/base.py#L289
[c-cache-108]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/db/cache.py#L108
[c-worker-55]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/ebooks/metadata/worker.py#L55
[c-plumber-747]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/ebooks/conversion/plumber.py#L747
[c-plumber-1269]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/ebooks/conversion/plumber.py#L1269
[c-ui-run]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/ui.py#L222-L251
[c-ui-getmeta]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/ui.py#L518-L535
[c-ui-setmeta]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/ui.py#L538-L557
[c-ui-imports]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/ui.py#L13-L38
[c-ui-config]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/ui.py#L62-L70
[c-ui-addplugin]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/ui.py#L572-L590
[c-ui-main]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/ui.py#L942-L944
[c-device-upload]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/gui2/device.py#L627-L655
[c-kobo-1062]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/devices/kobo/driver.py#L1062
[c-kobo-2911]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/devices/kobo/driver.py#L2911
[c-updater-index]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/gui2/dialogs/plugin_updater.py#L57-L58
[c-mirror-stats]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/setup/plugins_mirror.py#L600-L629
[c-pyqt5-shim]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/constants.py#L213-L217
[c-pyproject-5]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/pyproject.toml#L5
[c-pyproject-6]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/pyproject.toml#L6
[c-pyproject-9]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/pyproject.toml#L9
[c-pyproject-26]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/pyproject.toml#L26
[c-pyproject-52]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/pyproject.toml#L53
[c-pluginsloc]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/constants.py#L179
[c-resources-21]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/utils/resources.py#L21
[c-runpython]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/bypy/run-python.h#L74-L75
[c-install-30]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/setup/install.py#L30-L31
[c-extjson]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/setup/extensions.json
[c-img-14]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/utils/img.py#L14
[c-build-headless]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/setup/build.py#L623-L626
[c-sources-196]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/bypy/sources.json#L196
[c-sources-101]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/bypy/sources.json#L101
[c-sources-qt]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/bypy/sources.json#L545-L628
[c-vcvars]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/setup/build_environment.py#L42-L43
[c-zip-findspec]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/zipplugin.py#L261-L304
[c-zip-locate]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/zipplugin.py#L348-L366
[c-zip-load]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/zipplugin.py#L306-L329
[c-zip-minver]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/zipplugin.py#L333
[c-zip-platform]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/zipplugin.py#L338
[c-zip-exec]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/zipplugin.py#L211-L219
[c-zip-qicon]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/zipplugin.py#L62
[c-plugindir]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/utils/config_base.py#L20
[c-makeconfig]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/utils/config_base.py#L123-L125
[c-config-path]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/utils/config_base.py#L405-L406
[c-jsonconfig]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/utils/config.py#L410-L412
[c-xmlconfig]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/utils/config.py#L309-L318
[c-demo-config]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/manual/plugin_examples/interface_demo/config.py#L18
[c-warn-prefs]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/gui2/preferences/plugins.py#L321-L325
[c-warn-updater]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/gui2/dialogs/plugin_updater.py#L867-L871
[c917-warn-prefs]: https://github.com/kovidgoyal/calibre/blob/e6b9e09472f6e63f8a12bf376eb54836042f0f5f/src/calibre/gui2/preferences/plugins.py#L314-L325
[c917-warn-updater]: https://github.com/kovidgoyal/calibre/blob/e6b9e09472f6e63f8a12bf376eb54836042f0f5f/src/calibre/gui2/dialogs/plugin_updater.py#L918-L928
[c-configdir]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/constants.py#L376-L405
[c-portable]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/bypy/windows/portable.cpp#L177-L222
[n-cal-40]: https://github.com/NixOS/nixpkgs/blob/f4a03c008967841f2a0b3cb7c436fc6fc31671f6/pkgs/by-name/ca/calibre/package.nix#L40
[n-cal-43]: https://github.com/NixOS/nixpkgs/blob/f4a03c008967841f2a0b3cb7c436fc6fc31671f6/pkgs/by-name/ca/calibre/package.nix#L43
[n-cal-147]: https://github.com/NixOS/nixpkgs/blob/f4a03c008967841f2a0b3cb7c436fc6fc31671f6/pkgs/by-name/ca/calibre/package.nix#L147
[n-cal-336]: https://github.com/NixOS/nixpkgs/blob/f4a03c008967841f2a0b3cb7c436fc6fc31671f6/pkgs/by-name/ca/calibre/package.nix#L336
[n-fetchurl]: https://github.com/NixOS/nixpkgs/blob/f4a03c008967841f2a0b3cb7c436fc6fc31671f6/pkgs/build-support/fetchurl/default.nix#L168-L175
[n-xla]: https://github.com/NixOS/nixpkgs/blob/f4a03c008967841f2a0b3cb7c436fc6fc31671f6/pkgs/by-name/xl/xla/package.nix#L177-L193
[n-cpy-mingw]: https://github.com/NixOS/nixpkgs/blob/f4a03c008967841f2a0b3cb7c436fc6fc31671f6/pkgs/development/interpreters/python/cpython/default.nix#L436-L455
[u-regex]: https://raw.githubusercontent.com/mrabarnett/mrab-regex/2025.11.3/LICENSE.txt
[u-lxml]: https://raw.githubusercontent.com/lxml/lxml/lxml-6.0.2/LICENSE.txt
[u-libxml2]: https://gitlab.gnome.org/GNOME/libxml2/-/raw/v2.15.1/Copyright
[u-libxslt]: https://gitlab.gnome.org/GNOME/libxslt/-/raw/v1.1.45/Copyright
[u-html5parser]: https://raw.githubusercontent.com/kovidgoyal/html5-parser/v0.4.12/LICENSE
[u-cssparser]: https://raw.githubusercontent.com/ebook-utils/css-parser/v1.0.10/COPYING.LESSER
[u-icu]: https://raw.githubusercontent.com/unicode-org/icu/release-78.1/LICENSE
[u-mechanize]: https://raw.githubusercontent.com/python-mechanize/mechanize/v0.4.10/LICENSE
[u-bs4]: https://pypi.org/pypi/beautifulsoup4/4.14.3/json
[u-soupsieve]: https://raw.githubusercontent.com/facelessuser/soupsieve/2.8/LICENSE.md
[u-six]: https://raw.githubusercontent.com/benjaminp/six/1.17.0/LICENSE
[u-tzlocal]: https://raw.githubusercontent.com/regebro/tzlocal/5.3.1/LICENSE.txt
[u-dateutil]: https://raw.githubusercontent.com/dateutil/dateutil/2.9.0/LICENSE
[u-apsw]: https://raw.githubusercontent.com/rogerbinns/apsw/3.51.1.0/LICENSE
[u-msgpack]: https://raw.githubusercontent.com/msgpack/msgpack-python/v1.1.2/COPYING
[u-chardet]: https://raw.githubusercontent.com/chardet/chardet/5.2.0/LICENSE
[u-xxhash]: https://raw.githubusercontent.com/ifduyue/python-xxhash/v3.6.0/LICENSE
[u-hunspell]: https://raw.githubusercontent.com/hunspell/hunspell/v1.7.2/license.hunspell
[u-uchardet]: https://gitlab.freedesktop.org/uchardet/uchardet/-/raw/v0.0.8/src/uchardet.h
[u-podofo]: https://raw.githubusercontent.com/podofo/podofo/0.10.5/COPYING
[pyo3-license]: https://github.com/PyO3/pyo3/blob/f168538672f2c32e32f7c1b702a502ee92de1edf/Cargo.toml#L211
[pyo3-versions]: https://github.com/PyO3/pyo3/blob/f168538672f2c32e32f7c1b702a502ee92de1edf/pyo3-ffi/build.rs#L39-L42
[pyo3-init]: https://github.com/PyO3/pyo3/blob/f168538672f2c32e32f7c1b702a502ee92de1edf/src/interpreter_lifecycle.rs#L11-L23
[pyo3-marker-init]: https://github.com/PyO3/pyo3/blob/f168538672f2c32e32f7c1b702a502ee92de1edf/src/marker.rs#L452-L475
[pyo3-attach]: https://github.com/PyO3/pyo3/blob/f168538672f2c32e32f7c1b702a502ee92de1edf/src/marker.rs#L380-L414
[pyo3-embed]: https://github.com/PyO3/pyo3/blob/f168538672f2c32e32f7c1b702a502ee92de1edf/guide/src/building-and-distribution.md#L329-L366
[pyo3-rawdylib]: https://github.com/PyO3/pyo3/blob/f168538672f2c32e32f7c1b702a502ee92de1edf/guide/src/migration.md#L187-L195
[pyo3-cross]: https://github.com/PyO3/pyo3/blob/f168538672f2c32e32f7c1b702a502ee92de1edf/guide/src/building-and-distribution.md#L403-L416
[pyo3-576]: https://github.com/PyO3/pyo3/issues/576
[pyo3-3451]: https://github.com/PyO3/pyo3/issues/3451
[pbs-readme]: https://github.com/astral-sh/python-build-standalone/blob/48d61fcd7d85d7013b95576f62f779008c316a63/README.md#L7-L24
[pbs-targets]: https://github.com/astral-sh/python-build-standalone/blob/48d61fcd7d85d7013b95576f62f779008c316a63/docs/running.md#L60-L180
[pbs-musl]: https://github.com/astral-sh/python-build-standalone/blob/48d61fcd7d85d7013b95576f62f779008c316a63/docs/running.md#L322-L327
[pbs-licenses]: https://github.com/astral-sh/python-build-standalone/blob/48d61fcd7d85d7013b95576f62f779008c316a63/docs/running.md#L352-L371
[pbs-release]: https://github.com/astral-sh/python-build-standalone/releases/tag/20261124
[cpy-gil]: https://github.com/python/cpython/blob/df793163d5821791d4e7caf88885a2c11a107986/Doc/c-api/init.rst#L946-L1064
[cpy-asyncexc]: https://github.com/python/cpython/blob/df793163d5821791d4e7caf88885a2c11a107986/Doc/c-api/init.rst#L1666-L1675
[cpy-subinterp]: https://github.com/python/cpython/blob/df793163d5821791d4e7caf88885a2c11a107986/Doc/c-api/init.rst#L1998-L2007
[cpy-signal]: https://github.com/python/cpython/blob/df793163d5821791d4e7caf88885a2c11a107986/Doc/library/signal.rst#L36-L69
[blocking]: https://github.com/smol-rs/blocking/blob/e29a5e6979f56c7537b04ab17ca7bdceee66ef5f/src/lib.rs#L393-L422
[asyncproc]: https://github.com/smol-rs/async-process/blob/81112a911898d607d176d37b85f56a1da0061455/src/lib.rs#L684-L691
[asyncproc-unblock]: https://github.com/smol-rs/async-process/blob/81112a911898d607d176d37b85f56a1da0061455/src/lib.rs#L176-L181
[ms-knownfolder]: https://learn.microsoft.com/en-us/windows/win32/shell/knownfolderid
[ms-csidl]: https://learn.microsoft.com/en-us/windows/win32/shell/csidl
[ms-jobs]: https://learn.microsoft.com/en-us/windows/win32/procthread/job-objects
[ms-joblimit]: https://learn.microsoft.com/en-us/windows/win32/api/winnt/ns-winnt-jobobject_extended_limit_information
[ms-appcontainer]: https://learn.microsoft.com/en-us/windows/win32/secauthz/appcontainer-isolation
[ms-restricted]: https://learn.microsoft.com/en-us/windows/win32/secauthz/restricted-tokens
[apple-fspg]: https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/FileSystemProgrammingGuide/MacOSXDirectories/MacOSXDirectories.html
[apple-sandbox]: https://developer.apple.com/documentation/security/app-sandbox
[apple-forum]: https://developer.apple.com/forums/thread/777509
[xdg]: https://specifications.freedesktop.org/basedir/latest/
[man-setrlimit]: https://man7.org/linux/man-pages/man2/setrlimit.2.html
[man-seccomp]: https://man7.org/linux/man-pages/man2/seccomp.2.html
[landlock]: https://docs.kernel.org/userspace-api/landlock.html
[bwrap]: https://github.com/containers/bubblewrap/blob/362936aea0d5c6e70f7af75d2d44b5a914cb4ba2/README.md#L41-L56
[fx-metaguide]: https://github.com/hugobatista/intellireading-calibre-plugins/tree/1b74725d3913a958651ebd3a84a5214eeb53b97d/metaguide_filetypeplugin
[fx-metaguide-lic]: https://github.com/hugobatista/intellireading-calibre-plugins/blob/1b74725d3913a958651ebd3a84a5214eeb53b97d/LICENSE
[fx-hello]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/manual/plugin_examples/helloworld/__init__.py#L5
[fx-douban]: https://github.com/fugary/calibre-douban/tree/deea4743d177e8439103bece4cf8faa4ab4e0f4a
[fx-douban-lic]: https://github.com/fugary/calibre-douban/blob/deea4743d177e8439103bece4cf8faa4ab4e0f4a/LICENSE
[fx-hires]: https://github.com/lbschenkel/calibre-amazon-hires-covers/tree/0817db20922ecc9ceba781e13dc06aa1906b9b72
[fx-hires-lic]: https://github.com/lbschenkel/calibre-amazon-hires-covers/blob/0817db20922ecc9ceba781e13dc06aa1906b9b72/LICENSE.md
[c-zip-metapath]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/zipplugin.py#L411
[c-zip-pat]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/zipplugin.py#L266
[c-cachedir]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/constants.py#L127-L149
[n-py314]: https://github.com/NixOS/nixpkgs/blob/f4a03c008967841f2a0b3cb7c436fc6fc31671f6/pkgs/development/interpreters/python/default.nix#L19-L27
[pyo3-cfgabs]: https://github.com/PyO3/pyo3/blob/f168538672f2c32e32f7c1b702a502ee92de1edf/pyo3-build-config/src/impl_.rs#L654-L661
[pyo3-cfgfile]: https://github.com/PyO3/pyo3/blob/f168538672f2c32e32f7c1b702a502ee92de1edf/guide/src/building-and-distribution.md#L84
[pbs-license]: https://github.com/astral-sh/python-build-standalone/blob/48d61fcd7d85d7013b95576f62f779008c316a63/LICENSE
[pbs-downloads]: https://github.com/astral-sh/python-build-standalone/blob/48d61fcd7d85d7013b95576f62f779008c316a63/pythonbuild/downloads.json
[blocking-max]: https://github.com/smol-rs/blocking/blob/e29a5e6979f56c7537b04ab17ca7bdceee66ef5f/src/lib.rs#L11-L17
[asyncproc-thread]: https://github.com/smol-rs/async-process/blob/81112a911898d607d176d37b85f56a1da0061455/src/lib.rs#L7-L13
[c-ui-init-call]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/ui.py#L881
[c-ui-init-loop]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/ui.py#L841-L868
[c-ui-blacklist]: https://github.com/kovidgoyal/calibre/blob/d022762b4635598ce76cae248b68a27b091d3805/src/calibre/customize/ui.py#L832-L834
[pyo3-asyncexc]: https://github.com/PyO3/pyo3/blob/f168538672f2c32e32f7c1b702a502ee92de1edf/pyo3-ffi/src/pystate.rs#L62
[dirs-crate]: https://static.crates.io/crates/directories/directories-6.0.0.crate

[^qt]: **"Qt-free" here means module-level imports only.**
    - calibre's `src/` was followed at module level, seeded with every `calibre.*` import the plugin makes, including its lazy ones. calibre's own function-level imports were not followed (§2.2).
    - **KFX Output, 11.4 of tier 3's 20.0 points, reaches `qt.core` lazily**, through `calibre.utils.img` on its JXR-to-TIFF path. So tier 3 is not Qt-free for KFX Output's JXR images.
    - calibre's KoboTouch cover upload also imports `calibre.utils.img` lazily (§2.2).
