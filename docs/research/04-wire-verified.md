# 04: The wire protocol, tested against real calibre and headless KOReader

> [!WARNING]
> **LLM Disclosure**
>
> This post was authored by claude-opus-5-5 on behalf of @JPHutchins. It is Phase 1 of calibre-files ([#4][issue-4]): record real calibre ↔ KOReader sessions, probe KOReader with a minimal server, and settle doc 03's "Not verified" list before any protocol code is written. Every result below comes from a run whose fixture is committed in calibre-files, unless it is marked "from source".

**Status (2026-11-28):** tested on localhost with headless KOReader. The gate passed its last 6 full runs. One earlier failure is unexplained (see Not verified), and gates can't run concurrently on one machine. Not yet tested on a real e-reader, on Windows, or on a real LAN.

## Summary

- **Doc 03's six-step session works, on both KOReader variants tested.** The book lands in the inbox with a matching SHA-256, `.metadata.calibre` gets the entry, and KOReader shows "Received file 1/1" ([minimal][f-minimal-s], [master_plugin][f-minimal-m]).
- **Real calibre 9.17.0, driven headless in its GUI's call order, sends 9 request opcodes** (NOOP in three forms). KOReader answers with 5 reply shapes, and sometimes a parting NOOP. Every frame decodes into strict typed models that reject unknown fields ([one_book][f-one-s], [two_books][f-two-s], [password][f-pw-s], [discovery][f-disc-s]).
- **Doc 03's refusals exist only in newer KOReader.** On stable v2026.07.1, an lpath of `../escape.epub` really is written outside the inbox, and SEND_BOOK without `metadata` writes the file and then crashes KOReader ([§4](#4-refusals-and-the-koreader-version-gap)). June's calibre plugin (from her build, v2026.07.2-275 `afff28b`, run on the 2026.07.1 frontend) refuses both.
- **What may share a TCP read with book bytes matters.** If calibre's eject NOOP, or the bytes themselves with `wantsSendOkToSendbook: false`, share a read with the wrong thing, KOReader crashes or hangs, on both builds. A FREE_SPACE request, or the next SEND_BOOK, in the same read is safe ([§3](#3-what-may-share-a-read-with-book-bytes)).
- **calibre 9.6.0 (June's install) and 9.17.0 send the same wire protocol**, from source: no 9.6.0 session was recorded ([§1](#1-setup)).

## 1. Setup

| Component | Version | Source |
|---|---|---|
| calibre | 9.17.0 (nixpkgs; `driver.py` and `gui2/device.py` byte-identical to tag [`e6b9e09`][cal917]) | nixpkgs [`f4a03c0`][nixpkgs] |
| KOReader, variant `stable` | v2026.07.1, calibre.koplugin identical to tag [`9192014`][kos] | nixpkgs `f4a03c0` |
| KOReader, variant `master_plugin` | the same package with calibre.koplugin's `wireless.lua` and `extensions.lua` from [`afff28b`][koj] | [flake][cf-flake] |
| Harness | calibre-files `oracle/` | [`oracle/`][cf-oracle] |

- **June's KOReader** reports 2026.07.2-275. From git history (not a run): `v2026.07.2..master` is linear (359 commits, 0 merges), so exactly one commit sits at 275: `afff28b` (2026-10-22). Its calibre.koplugin tree (`0dda9b2d`) is identical to master [`1294bb3`][ko]'s, which docs 01–03 cite. Every plugin change since the tag predates it, and `v2026.07.1` → `v2026.07.2` changed nothing in the plugin. So:
  - the `stable` variant is the plugin of every 2026.07.x release;
  - `master_plugin` is the plugin on June's reader.
- **calibre 9.6.0 → 9.17.0**, from source. The raw `driver.py` diff is 1032 lines, almost all reformatting. After normalising both with `ast.unparse`, 22 lines differ:
  - the opcode table gains `GET_COLLECTIONS = 21` and `UPDATE_COLLECTIONS = 22` ([L278–L279][cal917-278]), which the driver never sends;
  - the listen socket gets `SO_REUSEADDR`;
  - there are four asserts and a parameter rename.
  `gui2/device.py` changes only types and refactors; the device-job order is unchanged.
- **Headless KOReader** ([`koreader.py`][cf-koreader]):
  - `SDL_VIDEODRIVER=dummy`, with no Xvfb;
  - `KO_HOME` in a per-run directory;
  - `settings.reader.lua` rendered from a typed model, with the inbox inside a per-run sandbox and `calibre_wireless_url` set, which skips discovery.
- **The user patch** ([`2-oracle.lua`][cf-patch], AGPL-3.0-or-later):
  - It broadcasts `StartWirelessConnection` once the calibre plugin is instantiated, and quits KOReader after the last connection.
  - It logs InfoMessage text. KOReader never logs "Received file"; it only shows it on screen. The native debug line `complete writing file` is asserted too.
- **Headless calibre** ([`drive.py`][cf-drive]) runs under `calibre-debug -e` and calls the wireless driver in `gui2/device.py`'s order:
  1. `startup` and `start_plugin`;
  2. poll `detect_managed_devices`, then `open`;
  3. `get_device_uid` and `specialize_global_preferences`;
  4. `get_device_information`, `card_prefix` and `free_space`;
  5. `set_library_info`, then `books` ×3;
  6. one keepalive probe;
  7. copy each book to a temp file, add a thumbnail, run `set_metadata`, then `upload_books` and `add_books_to_metadata`;
  8. `sync_booklists`, `card_prefix` and `free_space`;
  9. `eject`.
- **The recording proxy** ([`proxy.py`][cf-proxy], [`wire.py`][cf-wire]):
  - It keeps each read's size (a `chunk` event), each frame's declared length and typed message, and book bytes as length and SHA-256 only.
  - Fields that vary per run, or that would name the recording machine, are masked on the typed models ([`masks.py`][cf-masks]).
- **Reproduction** ([gate][cf-tasks]): `cd oracle && nix develop . -c camas gate` re-records every session and probe, and compares each with its fixture. The comparison covers event order, typed payloads after masking, and book lengths. It ignores timing, read boundaries, digests, KOReader's parting NOOP, and everything after the first close, because teardown is a race. So a green gate does not re-check teardown.

## 2. Doc 03's "Not verified" list

| Doc 03 item | Result | Fixture |
|---|---|---|
| Does skipping calibre's other post-handshake messages (`SET_LIBRARY_INFO`, `FREE_SPACE`, `GET_BOOK_COUNT` …) leave KOReader clean? | **Yes.** The minimal session sends none of them. KOReader receives the book, quits cleanly, and in another probe reconnects and receives a second book. Skipping `SET_CALIBRE_DEVICE_INFO` as well also works. | [minimal][f-minimal-s], [skip_set_device_info][f-skip-s] |
| Which kept metadata fields does KOReader's calibre search need? | **`title` and `authors`.** Without `title`, neither a title nor an author search finds the book. Without `authors`, only the author search fails. Dropping any one of the other eight kept fields changes nothing, and a book sent with only `title` and `authors` is found by both searches ([search_title_and_authors_only][f-s-ta]). Listing results in the search UI (`bookCatalog`) also reads `lpath`; that was not exercised. (Searches go through `CalibreSearch:findBooks` with the default options.) | [search_without_title][f-s-title], [search_without_authors][f-s-authors], `search_without_*` |
| Password challenge/response format | **`passwordHash` is SHA-1(password ‖ challenge), lowercase hex.** Real calibre sends a random `passwordChallenge`, accepts the hash, and the session proceeds. A `DISPLAY_MESSAGE` with `messageKind: 1` makes KOReader log "invalid password". | [password_accepted][f-pw-ok], [password_rejected][f-pw-no], [password session][f-pw-s] |
| Behaviour with `wantsSendOkToSendbook: false` | **Unsafe.** It works only if the book bytes arrive in a later read than SEND_BOOK; see §3. | [no_send_ok_paced][f-nso-paced], [no_send_ok_bytes_with_send_book][f-nso-coal] |

Two further confirmations:
- **The 1 s window ([01 §2](01-handshake-failure.md#2-why-koreader-closes-the-connection-there)).** With `GET_DEVICE_INFORMATION` delayed 1.5 s, KOReader logs "handshake timeout" and closes the connection. With a 0.3 s delay the book lands ([handshake_late][f-hs-late], [handshake_in_time][f-hs-ok]).
- **Discovery (doc 03 "Discovery")** works on localhost ([discovery][f-disc-s]):
  - KOReader broadcasts `hello` from UDP 8134.
  - calibre answers `calibre wireless device client (on <host>);8080,<port>` from its first free broadcast port.
  - KOReader connects to the reply's source host and last port, as doc 03 read ([`find_calibre_server`][kos-133]).
  - The recording uses a relay that holds calibre's first broadcast port, so both datagrams could be captured. KOReader connected to the source address of the reply datagram, which in an early run was the machine's eth0 address rather than 127.0.0.1.

## 3. What may share a read with book bytes

After SEND_BOOK, stable KOReader switches its socket to a raw callback ([L653][kos-653]). The callback calls `self.re(true)` after every chunk ([L688][kos-688]). On the chunk that completes the book, it first hands any leftover bytes from the same read to `onReceiveJSON` ([L685][kos-685]). `afff28b` has the same structure ([L778][koj-778], [L781][koj-781]).

Each probe below writes both pieces in **one `write`**, so the outcome doesn't depend on timing. Each ran on both variants with the same outcome.

| What shares the write with the book's last bytes | Result | Fixture (stable / master_plugin) |
|---|---|---|
| The eject `NOOP {ejecting: true}` | **KOReader crashes**: `wireless.lua:688: attempt to call field 're' (a nil value)`, though the book has landed. From source: the eject makes the coroutine disconnect, which sets `self.re = nil` ([L365][kos-365]), and L688 then calls it. | [s][f-ej-s] / [m][f-ej-m] |
| `FREE_SPACE`, with the eject sent once its reply arrives | **Clean.** The reply comes back, the eject is answered, and KOReader quits normally. | [s][f-fs-s] / [m][f-fs-m] |
| The next book's `SEND_BOOK` | **Clean.** Both books land and both are listed. | [s][f-nb-s] / [m][f-nb-m] |
| The book bytes themselves, with `wantsSendOkToSendbook: false` (bytes in the SEND_BOOK write) | **KOReader hangs.** It logs `write to file` but never `complete writing file`. From source: `onReceiveJSON` keeps the unparsed remainder in `self.buffer` and returns ([L399–L412][kos-399]), so the bytes never reach the raw callback; the next frame (the eject) is then written into the book. | [s][f-nso-coal] / [m][f-nso-coal-m] |
| Nothing: the eject 0.5 s later (minimal session) | Clean, but it is a race | [s][f-minimal-s] / [m][f-minimal-m] |

**What real calibre does after book bytes.** In the golden sessions [one_book][f-one-s] and [two_books][f-two-s], on both variants:
- the book bytes ended on a read boundary: 8192 + 3946 bytes for the first book in every session; the second book in two_books 12288 + 6001 (stable) and 16384 + 1905 (master_plugin);
- the next frame, `SEND_BOOKLISTS` or the next `SEND_BOOK`, arrived about 4 ms later in its own read;
- calibre sends the eject only after a `FREE_SPACE` reply ([`free_space`][cal917-1341], [`eject`][cal917-1531]).
That is two observations, not a guarantee. calibre's design (a reply between the last book and the eject) is what keeps it safe.

The calibre-files Phase 2 rule adopted from these results ([#5][issue-5]):
- always `wantsSendOkToSendbook: true`;
- after the last book, send `FREE_SPACE` and eject only after its reply;
- the next `SEND_BOOK` may share a write with book bytes;
- no timing pauses.

## 4. Refusals and the KOReader version gap

Doc 03 described SEND_BOOK validation from master. Stable v2026.07.1 has none of it:
- it builds the path as `inbox_dir .. "/" .. arg.lpath` ([L626][kos-626]);
- its only `ERROR` reply is "No space left on device".
`afff28b` adds `isSafeLpath` ([L101][koj-101]), a `metadata` type check ([L694][koj-694]) and `refuse` ([L664][koj-664]).

The inbox sits inside a per-run sandbox, so an lpath one level up stays inside the run directory. Each case ran with `calibre_version` 9.17.0 and 4.17.0:

| Case | stable v2026.07.1 | master_plugin (`afff28b`) |
|---|---|---|
| lpath `../escape.epub` | **Written outside the inbox** (SHA-256 matches at `sandbox/escape.epub`) and **listed** in `.metadata.calibre`. No `ERROR` at either version ([new][f-rl-s], [old][f-rl-old-s]). | Nothing written. `ERROR` at 9.17.0 ([new][f-rl-m]); at 4.17.0 the refusal shows only on the reader ([old][f-rl-old-m]). |
| SEND_BOOK without `metadata` | **File written, then KOReader crashes**: `attempt to index local 'book' (a nil value)`, from `CalibreMetadata:updateBook` ([metadata.lua L143][kos-meta-143]). Not listed. No `ERROR` ([new][f-rm-s]). | Nothing written and not listed. `ERROR` at 9.17.0 ([new][f-rm-m]); at 4.17.0 KOReader answers `OK` with no `ERROR`. Whether a refusal shows on screen there was not recorded ([old][f-rm-old-m]). |

A server must therefore never send an unsafe lpath or a SEND_BOOK without `metadata`, whatever KOReader version is on the other end (calibre-files D-11).

`afff28b` also changes `extensionPathLengths` from 37 to the extension's own length ([L94][koj-94]). KOReader's init reply in the recordings shows `epub: 37` on stable and `epub: 4` on master_plugin ([one_book, stable][f-one-s]). This changes how calibre truncates long lpaths; that effect was not probed.

## 5. Corrections and additions to doc 03

- **Step 5's "Received file"** appears only on screen, not in KOReader's log. A test has to hook the InfoMessage, or assert `complete writing file`.
- **calibre's real session** is longer than six steps. After the handshake it sends:
  - `SET_CALIBRE_DEVICE_INFO`, `FREE_SPACE`, `SET_LIBRARY_INFO` (28 field-metadata entries) and `GET_BOOK_COUNT`;
  - `NOOP {count: 0}`, then a keepalive `NOOP {}`;
  - `FREE_SPACE` again before the first `SEND_BOOK`;
  - after the books, `SEND_BOOKLISTS` and `FREE_SPACE`, then the eject.
  KOReader has no handler for `SEND_BOOKLISTS` and sends no reply ([one_book][f-one-s]).
- **calibre rewrites each book** with its metadata and a cover thumbnail before upload, so the wire length differs from the library file (12138 bytes on the wire for a 1610-byte EPUB). The lpath is ASCII-folded: `Ünïcødé Bøøk — 測試` becomes `Unicode Book -- Ce Shi  - …` ([two_books][f-two-s]).
- **KOReader's first `device_info` reply** has no `device_store_uuid`. calibre then generates one in `SET_CALIBRE_DEVICE_INFO`.
- **KOReader's calibre socket reconnects without being asked.** When the server closed early, KOReader made further TCP connections. The count varied per run: 91–96 while hung in the `wantsSendOkToSendbook: false` case (until the harness killed it), and 0 or 1 after a handshake timeout or a password rejection. The source suggests this is the ZeroMQ STREAM socket under `StreamMessageQueue`, but that hasn't been isolated by a probe. A server should expect repeat connections from the same reader.
- **After the eject's `OK`,** KOReader may send a parting `NOOP {}`. It raced calibre's close: it reached the proxy in 2 of the 6 calibre sessions, after calibre had closed ([two_books][f-two-s]). A server must not wait for it.
- **calibre's `pages` field is unstable.** calibre counts pages in a background thread (`MaintainPageCounts`), so SEND_BOOK metadata carried `pages: 0` in one run and `1` in another of the same session. The fixtures mask it.
- **Books already in the inbox.**
  - After its GET_BOOK_COUNT reply, KOReader sends one `[0, {priKey, uuid, lpath, last_modified}]` frame per book.
  - A `NOOP {priKey}` is answered with that book's kept metadata.
  - On a second connection, these listed both books' lpaths and returned both titles, on both variants ([books_on_device][f-bod-s]).
- **KOReader echoes whatever `device_store_uuid` it was given**, including null. A server should send a real uuid, as calibre does.

## Not verified

- One unexplained gate failure: early on, a golden-session check failed after 1 s with no output, before calibre-tool errors were reported. It hasn't recurred. The later failures were the explained `pages` and parting-NOOP races, now masked, and the last 6 full runs passed. Another session's calibre was running at the time; the cause is unknown.
- Running two gates at once on one machine: they collide. The discovery relay and KOReader bind fixed UDP ports 54982 and 8134. Concurrent `calibredb` runs also failed (`calibredb exited 1`); a calibre single-instance lock is suspected, not confirmed. The gate's session and probe chains run sequentially.
- June's actual KOReader build. Its calibre plugin was tested, but on the 2026.07.1 frontend from nixpkgs.
- A real e-reader on Wi-Fi, including latency and the handshake window over a real link.
- calibre or the replacement server on Windows, and discovery across a real LAN and Windows Firewall.
- Large books, where `maxBookContentPacketLen` and read sizes differ; and lpaths long enough for `extensionPathLengths` to matter.
- KOReader's `GET_COLLECTIONS` / `UPDATE_COLLECTIONS` handlers in `afff28b`. calibre 9.17.0 never sends them.

[issue-4]: https://github.com/JPHutchins/calibre-files/issues/4
[issue-5]: https://github.com/JPHutchins/calibre-files/issues/5
[nixpkgs]: https://github.com/NixOS/nixpkgs/tree/f4a03c008967841f2a0b3cb7c436fc6fc31671f6
[cal917]: https://github.com/kovidgoyal/calibre/tree/e6b9e09472f6e63f8a12bf376eb54836042f0f5f
[cal917-278]: https://github.com/kovidgoyal/calibre/blob/e6b9e09472f6e63f8a12bf376eb54836042f0f5f/src/calibre/devices/smart_device_app/driver.py#L278-L279
[cal917-1341]: https://github.com/kovidgoyal/calibre/blob/e6b9e09472f6e63f8a12bf376eb54836042f0f5f/src/calibre/devices/smart_device_app/driver.py#L1341
[cal917-1531]: https://github.com/kovidgoyal/calibre/blob/e6b9e09472f6e63f8a12bf376eb54836042f0f5f/src/calibre/devices/smart_device_app/driver.py#L1531-L1533
[ko]: https://github.com/koreader/koreader/tree/1294bb3d377c51fdd0b7ef250620aee2ca08927c/plugins/calibre.koplugin
[kos]: https://github.com/koreader/koreader/tree/9192014d8bd82a91dc1012473be0f238dedfdb54/plugins/calibre.koplugin
[koj]: https://github.com/koreader/koreader/tree/afff28b107a7ea4ab5867b5e65dd054987ca1d99/plugins/calibre.koplugin
[kos-133]: https://github.com/koreader/koreader/blob/9192014d8bd82a91dc1012473be0f238dedfdb54/plugins/calibre.koplugin/wireless.lua#L127-L133
[kos-365]: https://github.com/koreader/koreader/blob/9192014d8bd82a91dc1012473be0f238dedfdb54/plugins/calibre.koplugin/wireless.lua#L365
[kos-399]: https://github.com/koreader/koreader/blob/9192014d8bd82a91dc1012473be0f238dedfdb54/plugins/calibre.koplugin/wireless.lua#L399-L412
[kos-626]: https://github.com/koreader/koreader/blob/9192014d8bd82a91dc1012473be0f238dedfdb54/plugins/calibre.koplugin/wireless.lua#L626
[kos-653]: https://github.com/koreader/koreader/blob/9192014d8bd82a91dc1012473be0f238dedfdb54/plugins/calibre.koplugin/wireless.lua#L653
[kos-685]: https://github.com/koreader/koreader/blob/9192014d8bd82a91dc1012473be0f238dedfdb54/plugins/calibre.koplugin/wireless.lua#L685
[kos-688]: https://github.com/koreader/koreader/blob/9192014d8bd82a91dc1012473be0f238dedfdb54/plugins/calibre.koplugin/wireless.lua#L688
[kos-meta-143]: https://github.com/koreader/koreader/blob/9192014d8bd82a91dc1012473be0f238dedfdb54/plugins/calibre.koplugin/metadata.lua#L142-L143
[koj-94]: https://github.com/koreader/koreader/blob/afff28b107a7ea4ab5867b5e65dd054987ca1d99/plugins/calibre.koplugin/wireless.lua#L94
[koj-101]: https://github.com/koreader/koreader/blob/afff28b107a7ea4ab5867b5e65dd054987ca1d99/plugins/calibre.koplugin/wireless.lua#L101
[koj-664]: https://github.com/koreader/koreader/blob/afff28b107a7ea4ab5867b5e65dd054987ca1d99/plugins/calibre.koplugin/wireless.lua#L664
[koj-694]: https://github.com/koreader/koreader/blob/afff28b107a7ea4ab5867b5e65dd054987ca1d99/plugins/calibre.koplugin/wireless.lua#L694
[koj-778]: https://github.com/koreader/koreader/blob/afff28b107a7ea4ab5867b5e65dd054987ca1d99/plugins/calibre.koplugin/wireless.lua#L778
[koj-781]: https://github.com/koreader/koreader/blob/afff28b107a7ea4ab5867b5e65dd054987ca1d99/plugins/calibre.koplugin/wireless.lua#L781
[cf-oracle]: https://github.com/JPHutchins/calibre-files/tree/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle
[cf-flake]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/flake.nix
[cf-tasks]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/tasks.py
[cf-koreader]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/wire_oracle/koreader.py
[cf-patch]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/koreader/patches/2-oracle.lua
[cf-drive]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/calibre/drive.py
[cf-proxy]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/wire_oracle/proxy.py
[cf-wire]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/wire_oracle/wire.py
[cf-masks]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/wire_oracle/masks.py
[f-minimal-s]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/probes/stable/minimal.json
[f-minimal-m]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/probes/master_plugin/minimal.json
[f-bod-s]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/probes/stable/books_on_device.json
[f-skip-s]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/probes/stable/skip_set_device_info.json
[f-s-title]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/probes/stable/search_without_title.json
[f-s-ta]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/probes/stable/search_title_and_authors_only.json
[f-s-authors]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/probes/stable/search_without_authors.json
[f-pw-ok]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/probes/stable/password_accepted.json
[f-pw-no]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/probes/stable/password_rejected.json
[f-nso-paced]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/probes/stable/no_send_ok_paced.json
[f-nso-coal]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/probes/stable/no_send_ok_bytes_with_send_book.json
[f-nso-coal-m]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/probes/master_plugin/no_send_ok_bytes_with_send_book.json
[f-hs-late]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/probes/stable/handshake_late.json
[f-hs-ok]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/probes/stable/handshake_in_time.json
[f-ej-s]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/probes/stable/eject_with_book.json
[f-ej-m]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/probes/master_plugin/eject_with_book.json
[f-fs-s]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/probes/stable/free_space_with_book.json
[f-fs-m]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/probes/master_plugin/free_space_with_book.json
[f-nb-s]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/probes/stable/next_book_with_bytes.json
[f-nb-m]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/probes/master_plugin/next_book_with_bytes.json
[f-rl-s]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/probes/stable/refusal_lpath_new.json
[f-rl-old-s]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/probes/stable/refusal_lpath_old.json
[f-rl-m]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/probes/master_plugin/refusal_lpath_new.json
[f-rl-old-m]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/probes/master_plugin/refusal_lpath_old.json
[f-rm-s]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/probes/stable/refusal_metadata_new.json
[f-rm-m]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/probes/master_plugin/refusal_metadata_new.json
[f-rm-old-m]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/probes/master_plugin/refusal_metadata_old.json
[f-one-s]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/sessions/stable/one_book.json
[f-two-s]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/sessions/stable/two_books.json
[f-pw-s]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/sessions/stable/password.json
[f-disc-s]: https://github.com/JPHutchins/calibre-files/blob/feaaa052e66640defa334b3a3fef587c5c36d6e7/oracle/fixtures/discovery/stable.json
