# 05: Desktop integration on Windows, macOS and Linux

> [!WARNING]
> **LLM Disclosure**
>
> This post was authored by claude-opus-5-5 on behalf of @JPHutchins. It is the Phase 5a research slice of calibre-files ([#12](https://github.com/JPHutchins/calibre-files/issues/12)): file associations, a "send to reader" verb, an "Open with" handler, firewalls, packaging and packaging licenses on each OS. Four researcher agents gathered primary sources, one per OS plus one for licenses. Their quotes were then checked and assembled here.

**Status (2026-11-28):** research done, nothing built or run. Every documentation URL was retrieved on 2026-11-28. Claims marked **inference** are reasoning from the cited text, not statements in it. Claims marked **UNVERIFIED** have no primary source yet; [§7](#7-probes-this-slice-did-not-run) lists probes and [§8](#8-not-verified) lists every unverified item.

**Sources outside the agreed set.** A few points rest on secondary sources: blogs.windows.com, an Apple Developer Forums post, Apple's retired Documentation Archive, and nixpkgs package metadata for a few licences ("archive" below). Each is labelled where it's used.

## Summary

- **File types.** KOReader advertises 21 extensions by default ([§1](#1-file-types)). The e-book formats are epub, fb2, mobi, azw, prc, pdb, djvu/djv and cbz. The rest (pdf, doc, docx, htm, html, xhtml, rtf, txt, md, zip, chm, xps) are generic types the user already opens with something else.
  - On macOS, only epub, pdf, html, rtf, txt and zip are confirmed system-declared UTIs. doc is in the legacy table only, md has a Swift constant only from macOS 27.0, and the rest weren't found.
  - **Recommendation for June:** register the "send to reader" verb for all 21, but claim the "Open with" handler only for the e-book formats. Generic types get the verb only, and never a default-handler claim.
- **Becoming the default handler.**
  - **Windows:** impossible since Windows 8. "Only the user can do that" ([vista-managing-defaults][ms-defaults8]).
  - **macOS:** possible from macOS 12 through `NSWorkspace.setDefaultApplication`, which asks for consent "If a change requires user consent". When it does is UNVERIFIED ([§3.1](#31-open-with)).
  - **Linux:** technically possible: `xdg-mime default` writes the user's `mimeapps.list`. Doing it from an installer is a policy choice ([§4.1](#41-open-with)).
  - **Recommendation:** register as a candidate only, everywhere, and leave the default to the user.
- **Declarative, per-user routes for the verb:**
  - Windows: `HKCU\Software\Classes\SystemFileAssociations\.<ext>\shell\<verb>`. That HKCU works there is inference ([§2.1](#21-the-verb)). It appears under "Show more options" on Windows 11.
  - macOS: none. Every Finder route needs code, or a workflow the user enables by hand ([§3.2](#32-the-verb)).
  - Linux: one file per file manager. That means Dolphin service menus and Nemo actions, plus a merge into Thunar's `uca.xml`. Nautilus has only its Scripts submenu ([§4.2](#42-the-verb-in-file-managers)).
- **The firewall decides the first-run experience.** Discovery and the listener both need unsolicited inbound traffic.
  - **Windows** blocks it by default. A non-admin user who gets the prompt ends up with block rules whatever they click ([§2.7](#27-windows-defender-firewall)). An installer with admin rights can add an allow rule scoped to the Private profile and the local subnet.
  - **macOS:** the application firewall prompts when an app it hasn't allowed gets a connection. **Inference:** software signed by a certificate authority is allowed automatically and unsigned software gets the prompt. Whether the firewall is on by default is UNVERIFIED. Separately, from macOS 15, Local Network privacy covers receiving and answering the UDP broadcast, but not accepting TCP ([§3.3](#33-firewall-and-local-network-privacy)).
  - **Linux:** probably nothing is needed on default Ubuntu and Fedora, the only distros checked. Fedora Workstation's default zone allows inbound ports 1025–65535, and Ubuntu's ufw is disabled by default. Whether ufw is installed on Ubuntu Desktop, and whether firewalld is enabled on Fedora Workstation, is UNVERIFIED ([§4.4](#44-firewalls)).
- **Packaging licenses (D-01)** ([§5](#5-packaging-and-licenses)). Two tools can embed code under a license the FSF list calls GPL-incompatible:
  - **WiX:** MS-RL code, from a Burn bundle, Util custom actions or the WixUI dialogs.
  - **NSIS:** CPL-1.0 code from its LZMA compressor, though NSIS grants a linking exception for that module. Its default zlib compressor is compatible.
  - **Our analysis:** both are separate executables, so the result is probably a permissible aggregate. Avoiding them removes the question.
  - **Licenses not fetched or not on the FSF list:** Inno Setup, bzip2, the Windows SDK (makeappx), and Apple's pkgbuild.
  - **AppImage:** its runtime statically links a patched LGPL-2.1 libfuse. That is compatible, but it brings source-offer duties.
  - **Is the tool in nixpkgs?** (Building our artifacts with it is untried.)
    - Yes: deb, rpm, Flatpak, NSIS, `wixl` MSIs, macOS flat packages (xar plus bomutils), and signing (rcodesign).
    - No: WiX, Inno Setup, MSIX tooling, and `appimagetool`.
    - nixpkgs doesn't support cross-compiling from Linux to macOS.
- **Verb UX.** A console app started from Explorer gets a console window. A GUI-subsystem app gets none, so it would show progress through a notification ([§6](#6-the-verbs-ux)). That choice is June's.

| | Windows | macOS | Linux |
|---|---|---|---|
| Verb | `SystemFileAssociations` per extension, in HKCU | NSServices in the `.app` (code), or a Quick Action the user enables | Dolphin service menu, Nemo action, Thunar uca, Nautilus script |
| Windows 11 top-level menu or Finder's top level | needs `IExplorerCommand` DLL + signed sparse package | Quick Actions submenu | n/a |
| "Open with" | `OpenWithProgids` + `Applications\<exe>` + `Capabilities` | `CFBundleDocumentTypes`, `LSHandlerRank=Alternate`, imported UTIs | `.desktop` `MimeType=` |
| Several files | static verb: shown for ≤15 items (Document) or ≤100 (Player); COM `DropTarget` + Player: no limit. Process per file: UNVERIFIED | one pasteboard of file URLs (Services) | `%F`/`%U` in one process |
| Firewall | default block; admin installer rule, Private + LocalSubnet | app firewall prompt unless CA-signed (inference; default on/off UNVERIFIED); Local Network consent for UDP | Fedora open ≥1025; Ubuntu ufw off |
| License-clean packager in nixpkgs (building with it untried) | NSIS (zlib), `wixl` without WixUI | xar + bomutils `.pkg`; rcodesign | deb, rpm, Flatpak |

## 1. File types

KOReader reports its formats in the `acceptedExtensions` field of its `OK` reply to `GET_INITIALIZATION_INFO` ([wireless.lua L496–L539][ko-wl-520]; see also doc 03, step 1). The list comes from [`extensions.lua` L10–L32][ko-ext-10]:

> `"epub", "fb2", "mobi", "azw", "xps", "doc", "docx", "djv", "djvu", "pdf", "cbz", "htm", "html", "xhtml", "pdb", "prc", "rtf", "txt", "md", "chm", "zip"`

- **Order.** `CalibreExtensions:get()` puts the user's default output format, `epub` unless changed, first ([L49–L62][ko-ext-49]).
- **The list can be replaced.** If `calibre-extensions.lua` in KOReader's data directory returns a table, that table replaces the list ([L34–L40][ko-ext-34]).
  - So a registration can only ever be a superset guess. The list KOReader actually advertises arrives at runtime.
  - **Inference:** a verb registered for a type the reader then refuses has to fail cleanly. D-11 already requires calibre-files to send only a supported extension.
- **Versions.** The list is identical at June's commit `afff28b`, at stable `v2026.07.1` (`9192014`) and at master `1294bb3`; only comments differ. No golden session in #4 records it yet, so this is read from source.

| ext | Kind | freedesktop MIME ([shared-mime-info][smi]) | Apple UTI | Windows |
|---|---|---|---|---|
| epub | e-book | `application/epub+zip` ([L115][smi-115], glob [L127][smi-127]) | `org.idpf.epub-container` (system, [UTType.epub][ut-epub]) | UNVERIFIED |
| fb2 | e-book | `application/x-fictionbook+xml` ([L3025][smi-3025]) | not system-declared: import | UNVERIFIED |
| mobi | e-book | `application/x-mobipocket-ebook` ([L4291][smi-4291]) | import | UNVERIFIED |
| azw | e-book | **no `*.azw` glob**; only `*.azw3` → `application/vnd.amazon.mobi8-ebook` ([L129–L132][smi-129]) | import | UNVERIFIED |
| prc | e-book | `application/x-mobipocket-ebook` ([L4296][smi-4296]) and `application/vnd.palm` ([L4950][smi-4950]) | import | UNVERIFIED |
| pdb | e-book | **ambiguous:** five types, including Plucker, AportisDoc, Palm and a chemistry format ([L422][smi-422], [L1937][smi-1937], [L1947][smi-1947], [L4440][smi-4440], [L4951][smi-4951]) | import | UNVERIFIED |
| djvu, djv | e-book / image | `image/vnd.djvu` ([L7217][smi-7217]) and `image/vnd.djvu+multipage` ([L7232][smi-7232]) | import | UNVERIFIED |
| cbz | comic | `application/vnd.comicbook+zip` ([L2223][smi-2223]) | import | UNVERIFIED |
| chm | help | `application/vnd.ms-htmlhelp` ([L2384][smi-2384]) | import | UNVERIFIED |
| xps | document | `application/vnd.ms-xpsdocument` ([L989][smi-989]) | import | UNVERIFIED |
| pdf | generic | `application/pdf` ([L228][smi-228]) | `com.adobe.pdf` (system) | UNVERIFIED |
| doc | generic | `application/msword` ([L1033][smi-1033]) | `com.microsoft.word.doc` (legacy table only, archive [UTIRef][ut-legacy]) | UNVERIFIED |
| docx | generic | `application/vnd.openxmlformats-officedocument.wordprocessingml.document` ([L9600][smi-9600]) | not found in Apple's lists | UNVERIFIED |
| htm, html | generic | `text/html` ([L8467][smi-8467]), weight 80 | `public.html` (system) | UNVERIFIED |
| xhtml | generic | `application/xhtml+xml` ([L5795][smi-5795]) | not found | UNVERIFIED |
| rtf | generic | `application/rtf` ([L451][smi-451]) | `public.rtf` (system) | UNVERIFIED |
| txt | generic | `text/plain` ([L7986][smi-7986]) | `public.plain-text` (system) | UNVERIFIED |
| md | generic | `text/markdown` ([L8600][smi-8600]) | `net.daringfireball.markdown`; the Swift constant exists from macOS 27.0 ([UTType.markdown][ut-md]). Whether older macOS declares the UTI is UNVERIFIED | UNVERIFIED |
| zip | generic | `application/zip` ([L5813][smi-5813]) | `public.zip-archive` (system) | UNVERIFIED |

- **Apple.** Apple says to import any type "the system doesn't declare", and not to redeclare one it does ([Defining file and data types][ut-define]).
  - The "import" cells mean the type isn't in Apple's published UTType constants or the legacy table.
  - The legacy table warns that Apple's own apps may declare other UTIs privately. That needs a Mac to check (`lsregister -dump`).
- **Windows.** No Microsoft page lists the extensions a clean Windows install associates. Every Windows cell is UNVERIFIED. The probe would be `assoc .<ext>` on a clean Windows 11 VM.
  - **Inference:** registering through `SystemFileAssociations\.<ext>` doesn't depend on our own ProgID ([§2.1](#21-the-verb)). Whether it works for an extension with no association at all is UNVERIFIED.
- **Linux.** shared-mime-info knows every type except `.azw`.
  - With no matching glob, a file is content-sniffed, and falls back to `application/octet-stream` only if no magic matches ([spec L915–L919][smi-spec-915]).
  - `application/x-mobipocket-ebook` has magic `BOOKMOBI` at offset 60 ([L4301–L4302][smi-4301]). That a real `.azw` file sniffs as this type is UNVERIFIED.
  - `.pdb` is ambiguous, so a MIME-filtered verb could miss or mis-match it. An extension filter is more reliable, and Nemo and Thunar offer one ([§4.2](#42-the-verb-in-file-managers)).

## 2. Windows

### 2.1 The verb

- **Use `SystemFileAssociations` to add a verb without taking over the file type.** [App Registration][ms-appreg]:
  > These SystemFileAssociationsregistrations are stable even when users change the default programs, and provide a location to register secondary verbs that will always be available for a particular file type.
- **A verb on our own ProgID would vanish** as soon as the user picks another default: "If the default program is changed, the information under the previous ProgID is no longer available" ([App Registration][ms-appreg]).
- **Avoid `HKCR\*`.** Microsoft says to "exercise caution and be sure to register your handler on the most specific type" ([Verbs best practices][ms-verbs-bp]). The same page says to prefix verbs with the vendor's name ("ISVName.verb").
- **Command form.** "You should always use quotation marks with arguments such as "%1"" ([Verbs and File Associations][ms-fa-verbs]).
- **Per-user registration.** "To make a file type registration visible to the current user only, create an entry for the file type in the HKEY_CURRENT_USER\Software\Classes subkey" ([File types][ms-fa-types]).
  - No Microsoft page names `HKCU\Software\Classes\SystemFileAssociations` explicitly.
  - **Inference:** it works, because the merged HKCR view "includes all subkeys of the HKEY_CURRENT_USER\Software\Classes key" ([Merged view of HKCR][ms-hkcr-merge]).
- **Notify the shell.** After any change, call `SHChangeNotify(SHCNE_ASSOCCHANGED, …)`. Otherwise "the change may not be recognized until after the system is rebooted" ([File types][ms-fa-types]).

### 2.2 "Open with"

- **`.<ext>\OpenWithProgids`** lists alternate ProgIDs: "The programs for these ProgIDs appear in the Open with menu" ([File types][ms-fa-types]; also [Open With dialog][ms-openwith]).
- **`Applications\<exe>`**
  - `SupportedTypes` "enables the application to be listed in the cascade menu of the Open with dialog box".
  - `FriendlyAppName` sets the display name.
  - Source: [App Registration][ms-appreg].
- **`RegisteredApplications` + `Capabilities\FileAssociations`** put the app in Default Programs ([Default Programs][ms-defprog]).
  - `ApplicationDescription` is required.
  - The page shows `RegisteredApplications` only under HKLM, and also says "This topic does not apply for Windows 10".
  - Whether an HKCU `RegisteredApplications` works is UNVERIFIED.
- **Setting the default.** "As of Windows 8 … Applications themselves can no longer query and change defaults. Only the user can do that" ([Managing defaults][ms-defaults8]).
  - `IApplicationAssociationRegistration::SetAppAsDefault` is "Not intended for use in Windows 8" ([SetAppAsDefault][ms-setappdefault]).
  - The UserChoice hash is undocumented.

### 2.3 Per-user vs per-machine

- **What HKCR merges.** HKCR merges HKLM and HKCU classes, and "The user-specific settings have priority over the default settings" ([HKEY_CLASSES_ROOT][ms-hkcr]).
- **Microsoft's recommendation.** "In Windows 7 and later, we strongly recommend you install applications per user rather than per machine" ([App Registration][ms-appreg]).
- **Defaults stay per-user.** "attempts by an application to modify default association behaviors at a machine level post-installation will be unsuccessful" ([Default Programs][ms-defprog]).
- **The conflict with the firewall.** A firewall rule needs admin rights ([§2.7](#27-windows-defender-firewall)). So a pure per-user install can't pre-register one. This is an open question for June.

### 2.4 Several selected files

From [Creating Shortcut Menu Handlers, "Employing the Verb Selection Model"][ms-ctxmenu]:

- **The default model.** "If the MultiSelectModel value is not specified, it is inferred … For COM-based methods (such as DropTarget and ExecuteCommand) Player is assumed, and for the other methods Document is assumed."
- **The three models.**
  - `Single` supports only one item.
  - `Player` supports "any number of items".
  - `Document` is for "verbs that create a top level window for each item".
- **Limits.** "When the number of items selected … is greater than the default limits outlined in the following table, the verb fails to appear":

  | Implementation | Document | Player |
  |---|---|---|
  | Legacy | 15 items | 100 items |
  | COM | 15 items | No limit |

- **`DropTarget`** "is not subject to the buffer size restrictions found in both DDE and the CreateProcess". Items arrive as a data object.
- **Command-line length.** Microsoft gives two figures: "limited to 2000 characters" ([Choosing a method][ms-shortcut-choose]), and "MAX_PATH * 2 characters" ([App Registration][ms-appreg]).
- **`%*`, `%L` and `%V`** are not documented on any Microsoft Learn page found. Every example uses `%1`–`%4`.
- **One process per file?** That a `Document`-model or `Player`-model command verb starts one process per selected file is **UNVERIFIED**. The docs say only "top level window for each item", and that a static verb "Does not enable re-use of an already running process" ([Choosing a method][ms-shortcut-choose]).
- **Design consequence (inference).**
  - A static `command` verb should assume **N processes**, one per file, started close together.
  - calibre-files then needs a **single-instance handoff**: the first process binds the listener, and later ones pass their path to it and exit. That design is correct whatever Explorer actually does.
  - The alternative is a COM `DropTarget`, which receives every item in one call and has no limit, but needs a registered COM server.

### 2.5 The Windows 11 top-level context menu

- **What it takes.** "Windows 11 apps extend the modern File Explorer context menu by implementing IExplorerCommand and registering the command with app identity. This applies to packaged desktop apps and to unpackaged Win32 apps that use a sparse package" ([Add a File Explorer context menu command][ms-win11menu]).
  - **The parts:** a native DLL exposing `IExplorerCommand`, a `windows.comServer` extension, and a `windows.fileExplorerContextMenus` extension in the package manifest.
  - "The DLL architecture must match the File Explorer architecture that loads it."
  - Manifest element: [`desktop4:FileExplorerContextMenus`][ms-fecm].
- **A non-MSIX installer can do it** by registering an identity package. The external-location route works "without switching to full MSIX packaging or changing your existing installer" ([Grant package identity][ms-identity]).
  - **Registration:** per-user with `Add-AppxPackage -Path … -ExternalLocation …`, or machine-wide with `Add-AppxProvisionedPackage`.
  - **Certificate.** "the identity package must be signed with a certificate that is trusted on the target computer … a production certificate from an IT Department or a service like Azure Trusted Signing will be required …"
  - **Minimum build.** The sample manifest's `MinVersion` is `10.0.19041.0`, "recommended for maximum reach across Windows 10 and Windows 11". The page also says "The AllowExternalContent feature used here was introduced in Windows build 10.0.19041.0", and to skip registration on older builds.
- **Classic registry verbs** stay under "Show more options".
  - Learn says only "Use Show more options only to inspect legacy context-menu extensions" ([Add a File Explorer context menu command][ms-win11menu]).
  - The blog it links (blogs.windows.com, secondary) says "'Show more options' loads the Windows 10 context menu as-is" and "No commands have been removed entirely" ([Windows blog][ms-blog-win11]).
- **The minimum, then:** a signed sparse package plus a COM DLL, in Rust, for the Explorer architecture. Without it, the verb is one click deeper, under "Show more options".

### 2.6 Send To

No Microsoft Learn page documents the Send To folder, or how it passes several files. **UNVERIFIED.** It's a probe candidate: drop a shortcut in `shell:sendto`, then select 1, 20 and 200 files.

### 2.7 Windows Defender Firewall

From [Windows Firewall rules][ms-fw-rules]:

- **Inbound is blocked by default.** "Since there's a default block action in Windows Firewall, you must create inbound exception rules to allow the traffic. It's common for the app or the app installer itself to add this firewall rule."
- **The prompt.**
  > If the user has admin permissions, they're prompted. If they respond No or cancel the prompt, block rules are created. Two rules are typically created, one each for TCP and UDP traffic. If the user isn't a local admin and they are prompted, block rules are created. It doesn't matter what option is selected.
- **Block rules stick.** "once the rules are added, they must be deleted to generate the prompt again. If not, the traffic continues to be blocked."
- **Rules need full paths.** "You can only create rules using the full path to the application(s)."
- **Profile guidance.** For a sharing app used on private networks, create the rules in all three profiles but "only enable the firewall rule group containing your rules on the private profile". For home use, restrict the remote address to "Local Subnet only".
- **Public is the default profile.** It is "the default profile for unidentified networks" ([Windows Firewall overview][ms-fw]).
- **Registering ahead of time.**
  - `netsh advfirewall firewall add rule … dir=in action=allow program="…" profile=private remoteip=LocalSubnet`, from an elevated prompt ([netsh advfirewall][ms-netsh]).
  - Or the COM API: "add the firewall rules during component installation by using the Windows Firewall public COM APIs … INetFwPolicy2 … INetFwRules::Add" ([Set up processes][ms-fw-com]; [INetFwRule][ms-inetfwrule]).
- **UDP replies.** "If a computer sends a broadcast packet, a unicast response is allowed for three seconds" ([put_UnicastResponsesToMulticastBroadcastDisabled][ms-fw-unicast]).
  - **Inference:** that exemption covers the reader, which sends the broadcast. calibre-files *receives* it on UDP 54982/48123/39001/44044/59678 ([doc 03](03-wire-protocol.md), from KOReader wireless.lua L31 and calibre driver.py L249) and accepts TCP, so both need an inbound allow rule. calibre-files' replies are outbound, and outbound traffic is allowed by default ([Configure][ms-fw-configure]).
- **UNVERIFIED:**
  - whether the prompt names the exe;
  - which profile a prompt-created rule covers;
  - whether `INetFwRules::Add` documents an admin requirement.

**For D-11 (inference).** A rule restricted to `program=<full path>`, the Private profile and `LocalSubnet` keeps exposure to the LAN on networks the user marked private. Listeners still exist only while sending (D-11).

### 2.8 Console, GUI subsystem and notifications

- **The subsystem decides whether a console window appears.**
  - "The system creates a new console when it starts a console process"; "GUI processes are not attached to a console when they are created" ([Creation of a console][ms-console]).
  - `/SUBSYSTEM:WINDOWS` declares that "The application doesn't require a console" ([/SUBSYSTEM][ms-subsystem]).
- **Windows 11 24H2 adds `consoleAllocationPolicy`.**
  - A console-subsystem exe can declare `<consoleAllocationPolicy>detached</consoleAllocationPolicy>` in its manifest and get no console when launched from Explorer. "This feature requires Windows 11 24H2 (build 26100) or later" ([Console allocation policy][ms-console-policy]).
  - This would let one binary serve as both the CLI and the verb target.
- **Windows Terminal** can be the default terminal "in all versions of Windows 11" ([Install Windows Terminal][ms-terminal]). So a console verb may open in Terminal or in conhost, depending on the user's setting.
- **Toast notifications.**
  - The Windows App SDK's `AppNotificationManager` works unpackaged: "Package identity required: No" ([App notifications][ms-notif]).
  - For unpackaged apps, `Register()` "automatically sets up the COM server registration … You don't need to configure COM activation or an AUMID manually" ([console app quickstart][ms-notif-console]).
  - The older WinRT route needs a Start-menu shortcut with an AppUserModelID ([Enable desktop toast][ms-toast-aumid]).

## 3. macOS

### 3.1 "Open with"

- **Ranks.** `LSHandlerRank` takes `Owner`, `Default`, `Alternate` or `None` ([LSHandlerRank][ap-rank]). The descriptions are only in the archive ([CoreFoundation keys][ap-cfkeys]):
  - Alternate: "this app is a secondary viewer of files of this type";
  - "The order of precedence is: Owner, Default, Alternate."
  - **Inference:** `Alternate` with `CFBundleTypeRole=Viewer` lists calibre-files under "Open With" without competing to be the default. `Default` would compete for generic types.
- **`LSItemContentTypes`** takes UTIs, which "must be spelled out explicitly" (archive, same page).
- **Launch Services registration needs a `.app`.** The Finder registers apps "when they are dragged onto the user's disk", and a background tool scans the Applications folders at boot and login. An installer can call `LSRegisterURL` (archive, [Launch Services concepts][ap-ls]).
- **Delivering the files needs code.**
  - Files opened through "Open with" reach the app through `NSApplicationDelegate application(_:open:)` ([application(_:open:)][ap-open]).
  - **Inference:** a Rust app needs Objective-C runtime bindings for this, for example the `objc2` crates (not checked).
- **Setting the default.**
  - **By the user:** Get Info → "Open with" → "Change All" ([Mac help][ap-changeall]).
  - **By the app:** `NSWorkspace.setDefaultApplication(at:toOpen:completion:)` exists from macOS 12: "If a change requires user consent, the system asks the user for consent" ([setDefaultApplication][ap-setdefault]).
  - When it requires consent is UNVERIFIED.
- **Imported UTIs.** Declare in `UTImportedTypeDeclarations` "if … it's a proprietary file format the system doesn't declare", and "If your app uses a type that this framework provides, don't redeclare it" ([Defining file and data types][ut-define]). Which types need importing is in [§1](#1-file-types).

### 3.2 The verb

| Route | What it needs | Several files | Notes |
|---|---|---|---|
| **Quick Action** (Automator or Shortcuts) | a workflow file; Shortcuts needs the user to turn it on under System Settings → Privacy & Security → Extensions → Finder ([Shortcuts][ap-shortcuts-qa]) | — | "available from Finder windows, the Services menu, or the Quick Actions menu" ([Automator][ap-automator-qa]) |
| **NSServices** in the `.app`'s Info.plist | `NSSendFileTypes` (UTIs), `NSRequiredContext` (required, even if empty), `NSMessage` → an Objective-C method on a registered provider object; (archive, [Services properties][ap-services]); install in an Applications folder, then log out and back in, or call `NSUpdateDynamicServices` (archive, [Providing a service][ap-services-provide]) | one pasteboard of file URLs | **inference:** needs Objective-C bindings in Rust |
| **Finder Sync extension** | an app extension | — | menus only "inside a monitored folder"; "not intended as a general tool for modifying the Finder's user interface" (archive, [Finder Sync][ap-findersync]) — **poor fit** |
| **Share extension** | an app extension | — | Control-click → Share (archive, [Share][ap-share]) |

- **Signing app extensions.** "You must code sign your containing app and its contained app extensions"; templates include App Sandbox by default (archive, [Creating an app extension][ap-appex]).
- **Sandbox.** That every app extension *must* be sandboxed rests only on an Apple Developer Forums post by Apple DTS: "In general, all app extensions must be sandboxed" ([forum thread 738407][ap-forum-sandbox]). That is secondary.
- **Where a Services entry appears** in Finder's Control-click menu (Services or Quick Actions) is UNVERIFIED.
- **Inference:** NSServices is the lightest route that ships inside the `.app` with no extension and no sandbox. The user still sees it one submenu deep.

### 3.3 Firewall and Local Network privacy

- **The application firewall.**
  - **What happens on a connection.** "an alert message appears asking if you want to allow or deny the connection … Until you take action, the message remains, and any attempts to connect to the app are denied" ([Mac help: firewall][ap-fw]).
  - **What is allowed automatically.** "Automatically allow downloaded signed software to receive incoming connections — Allow downloaded apps and services that are signed by a valid certificate authority" ([Mac help: firewall options][ap-fw-opts]).
  - **Inference:** ad-hoc and unsigned builds get the prompt; Developer ID builds don't.
  - Whether the firewall is on out of the box is UNVERIFIED.
- **Local Network privacy, from macOS 15** ([TN3179][ap-tn3179]):
  - Its table marks "Listening for and accepting incoming TCP connections" as **no**, so accepting TCP needs no consent.
  - It marks "Receiving an incoming UDP broadcast" and "Sending a UDP unicast" as **yes**, so answering discovery does.
  - It covers BSD sockets.
  - **Exemptions:** launchd daemons, root, and "Command-line tools run from Terminal or over SSH". A `.app` launched from Finder isn't exempt.
  - **Requirements:**
    - add `NSLocalNetworkUsageDescription`;
    - the identity is the code signature, so sign "with an Apple-issued code-signing identity";
    - "The multicast entitlement isn't required on macOS".
- **The consequence for D-11's discovery responder (inference).** Under Finder, the first discovery reply triggers a consent prompt. If the user declines, discovery fails and KOReader would need a manual `host:port`. Run from Terminal, the CLI is exempt.

### 3.4 Gatekeeper, signing and notarization

- **No more Control-click override.** "In macOS Sequoia, users will no longer be able to Control-click to override Gatekeeper … They'll need to visit System Settings > Privacy & Security" ([Apple news][ap-sequoia]).
  - "Open Anyway" "is available for about an hour after you try to open the app" ([Mac help][ap-openanyway]).
- **Notarization needs a "Developer ID" certificate and the Hardened Runtime** ([Notarizing][ap-notarize]).
  - Only the Account Holder of an Apple Developer Program team can create one ([Developer ID][ap-devid]).
  - The program costs "99 USD per membership year" ([What's included][ap-cost]).
- **Notarizing from Linux works.**
  - The Notary REST API exists "where you need to avoid a macOS dependency" ([Notary API][ap-notaryapi]).
  - `rcodesign` (MPL-2.0) ([Cargo.toml][rcodesign-toml]) does "Signing, notarizing, and stapling directory bundles (e.g. `.app` directories)", and "doesn't require any 3rd party or proprietary software" ([README L6–L16][rcodesign-readme]).

### 3.5 Building from Linux or on a darwin runner (D-05)

- **Rust.** `aarch64-apple-darwin` is Tier 1 and `x86_64-apple-darwin` Tier 2 ([platform support][rs-tiers]). Cross-compiling "may require Xcode or the macOS SDK (MacOSX.sdk) … to compile C code and to link" ([apple-darwin][rs-darwin]).
- **Apple's SDK license.** The Xcode and Apple SDKs Agreement (EA2002, [PDF][ap-xcode-sla]):
  - §2.5: "You are expressly prohibited from separately using the Apple SDKs or attempting to run any part of the Apple Software on non-Apple-branded hardware".
  - §2.7: "You agree not to, install, use or run the Apple Software … on any non-Apple-branded computer".
  - **Inference:** linking against Apple's SDK on a Linux runner would breach those terms.
- **osxcross's "Open SDK"** is built from open source only, with link stubs that are "enough for languages that declare what they use themselves, such as Rust". It "is not a full replacement for Apple's SDKs" and lacks LaunchServices headers ([osxcross README.SDK.md][osxcross-sdk]).
- **nixpkgs.** "Cross-compilation from Linux is not currently supported" ([nixpkgs platform notes][nix-darwin-cross]).
- **Inference:** build on a darwin runner. The D-10 macOS smoke row has to run on one anyway. Signing and notarizing can stay on Linux with rcodesign, if June wants to keep secrets off the darwin runner.

## 4. Linux

### 4.1 "Open with"

- **`MimeType=` in a `.desktop` file.**
  - It lists "The MIME type(s) supported by this application" ([Desktop Entry spec L693][xs-de-693]).
  - "There should be no priority for MIME Types in this field" ([L1129][xs-de-1129]).
- **Exec field codes.**
  - `%F`: "Each file is passed as a separate argument" ([L905][xs-de-905]).
  - `%f`: "A single file name … even if multiple files are selected", for which launchers "should probably spawn and execute multiple copies" ([L891][xs-de-891]).
- **Where the file goes.** Per-user files go in `~/.local/share/applications` ([basedir L138][xs-bd-138]; [menu spec L2307][xs-menu-2307]). System-wide files go in `/usr/share/applications`.
- **Defaults.**
  - The user's `$XDG_CONFIG_HOME/mimeapps.list` `[Default Applications]` group decides ([MIME Apps spec L49][xs-ma-49], [L104][xs-ma-104]).
  - `xdg-mime default app.desktop type` writes it, and "is for use inside a desktop session only" ([xdg-mime.xml L127][xu-127], [L154][xu-154]).
  - An installer should not set it for the user. Leaving the `.desktop` file in place is enough to be a candidate.
- **`update-desktop-database`** rebuilds `mimeinfo.cache` ([man page][dfu-man]). The Desktop Entry spec's text about that cache is commented out, so it isn't normative ([L1134–L1194][xs-de-1134]).

### 4.2 The verb in file managers

| File manager | File and location | Per-user | Declarative | Filter | Several files |
|---|---|---|---|---|---|
| **Dolphin** (KDE) | `~/.local/share/kio/servicemenus/*.desktop`, or `/usr/share/kio/servicemenus`; in the per-user location it must be **executable** ([KDE docs L22–L35][kde-sm-22]) | yes | yes | `MimeType=` | `%U` ([L146][kde-sm-146]) |
| **Nemo** (Cinnamon) | `~/.local/share/nemo/actions/*.nemo_action` ([L597][nemo-597]), or `$XDG_DATA_DIRS/nemo/actions` | yes | yes | `Extensions=` or `Mimetypes=` ([sample L60–L66][nemo-sample-60]) | `%F`, `Selection=m` ([L19][nemo-sample-19], [L48][nemo-sample-48]) |
| **Thunar** (Xfce) | one shared `Thunar/uca.xml` in the XDG config dir ([L253][thu-253]) | yes, but it's one file to merge into | yes (XML) | glob patterns + coarse categories, no MIME ([uca.xml.in][thu-uca]) | `%F` ([uca-README L16–L17][thu-readme]) |
| **Nautilus** (GNOME) | `~/.local/share/nautilus/scripts/` ([L125][nau-125]); shown under a **Scripts** submenu, for every file ([GNOME help L73–L77][gud-73]) | yes | no (an executable) | none | argv, plus `NAUTILUS_SCRIPT_SELECTED_FILE_PATHS` ([L5108][nau-5108]) |
| **Nautilus extension** | nautilus-python: `~/.local/share/nautilus-python/extensions` ([README L17][npy-17]) | yes | no (Python, and nautilus-python must be installed) | in code | in code |

- Current Nautilus has **no declarative action format**. That is inferred from the source: the only per-user data dirs it reads are `scripts` and `tags`.
- Caja (MATE) was not researched.

### 4.3 Flatpak

- **Network.** `--share=network` gives "Access the network" ([sandbox permissions L85][fpd-85]).
  - In code, `--unshare-net` is passed to bwrap only without it ([flatpak-run.c L406–L410][fp-run-406]), so the app shares the host's network namespace.
  - **Inference:** binding a TCP listener and receiving broadcasts then work as on the host. No doc states it.
- **Files.** An exported `.desktop` file's `%f`/`%F` is rewritten to `--file-forwarding` ([flatpak-dir.c L8955–L8973][fp-dir-8955]). So "Open with" files reach the app through the document portal without a `--filesystem` grant ([flatpak-run docs L892–L897][fp-run-doc-892]).
- **Exports.**
  - A Flatpak exports `.desktop` files ([conventions L183–L192][fpd-conv-183]), and `MimeType` is an allowed key in them ([flatpak-dir.c L324][fp-dir-324]).
  - The export allowlist is `share/applications`, `share/icons`, `share/dbus-1/services`, `share/gnome-shell/search-providers`, `share/krunner/dbusplugins`, `share/mime/packages`, `share/metainfo` and `bin` ([flatpak-dir.c L9304–L9311][fp-dir-9304]). Flatpak's own source notes that `kio/servicemenus` is not exported ([L404–L409][fp-dir-404]).
  - So **a Flatpak can be an "Open with" handler but can't install file-manager verbs.**

### 4.4 Firewalls

- **Ubuntu.** "The default firewall configuration tool for Ubuntu is `ufw`" and "`ufw` by default is initially disabled" ([Ubuntu Server docs L16–L18][usd-fw]).
  - Whether ufw is *installed* on Ubuntu Desktop is UNVERIFIED. The `standard` seed lists `(ufw)` ([seed][ubuntu-seed]).
- **Fedora Workstation.** Its default zone opens `udp 1025-65535` and `tcp 1025-65535` ([FedoraWorkstation.xml L8–L9][fedfw-zone]).
  - The zone file lives in Fedora's packaging repo, not upstream firewalld. The spec file makes it the default zone for the workstation, silverblue, kde and kinoite variants ([firewalld.spec L180][fedfw-spec-180], [L224–L225][fedfw-spec-224]).
  - Every calibre port is ≥1025, so all are open by default there. Whether firewalld is enabled by default is UNVERIFIED.

## 5. Packaging and licenses

**How to read the table.**
- **Embedded** means the tool's own code or data that ends up inside our artifact.
- **The FSF column** quotes the FSF license list's verdict on that license ([FSF list][fsf]). "Not listed" means the FSF gives no opinion.
- **GPL-3.0-only (D-01a), inference.** Some FSF entries name version 3 explicitly: Apache-2.0 ("version 3"), LGPL-2.1 ("GPLv3") and MPL-2.0 ("all later versions"). Others, such as zlib, Expat and BSD, just say "the GPL". We read each "compatible" verdict as holding for GPL-3.0-only too.
- **Aggregate is our analysis, not the FSF's.** The FSF FAQ says "The GPL permits you to create and distribute an aggregate, even when the licenses of the other software are nonfree or GPL-incompatible", and "If the modules are included in the same executable file, they are definitely combined in one program" ([GPL FAQ][fsf-aggregate]). Every embedded stub below runs as its own executable, or inside `msiexec`, and never links with calibre-files.
- **Tool output.** A tool's license reaches its output only if "substantial parts of the output are copied … from text in your program" ([GPL FAQ][fsf-output]). So pure archive formats carry nothing.

| Tool | What gets embedded | License | FSF list | Aggregate? (our analysis) | nixpkgs | Runs on Linux |
|---|---|---|---|---|---|---|
| **WiX** ≥ v4 | Burn bundle engine ([stub.cpp][wix-stub]); Util CA DLL ([UtilExtension][wix-util]); WixUI `uica.dll` + bitmaps ([Common_Platform][wix-ui]); plain MSI: nothing (UNVERIFIED) | MS-RL ([LICENSE.TXT][wix-lic]); v6+ binaries also carry the OSMF EULA, a fee for users with revenue ≥ US$10,000 that "is not a license fee" ([OSMFEULA][wix-osmf]) | "incompatible with the GNU GPL, and we urge you not to use the Ms-RL" | yes, separate executables; MS-RL §3(A) source duty for those files | no | no |
| **msitools `wixl`** | nothing, unless its WixUI copy is used, which is MS-RL ([data/ext/ui][wixl-ui]) | LGPL-2.1+ ([copyright][wixl-lic]) | LGPL-2.1: "compatible with GPLv2 and GPLv3" | — | `msitools` ([pkg][nix-msitools]) | yes |
| **MSIX** (makeappx; msix-packaging) | only manifest, block map, signature ([MSIX overview][ms-msix]) | msix-packaging: MIT ([LICENSE][msix-lic]); Windows SDK license not fetched | Expat: compatible | — | no | msix-packaging builds on Linux; packing is off by default, needs `-DMSIX_PACK=on`; untested |
| **Inno Setup** | Setup/SetupLdr stub, with Pascal Script, LZMA, zlib, bzip2, zstd, 7-Zip per [SBOM][inno-sbom]; Delphi RTL (license not in SBOM) | custom zlib-like with a notice-retention clause ([license.txt][inno-lic]) | **not listed** | yes | no | no (Wine untested) |
| **NSIS** | per-compressor stub + plugins ([SConstruct][nsis-scons]) | zlib/libpng; bzip2 module: bzip2 license; LZMA module: CPL-1.0, with a linking exception ([COPYING][nsis-lic], [L141–L144][nsis-lzma-exc]) | zlib: "compatible with the GPL"; CPL-1.0: "incompatible with the GNU GPL"; bzip2: not listed | yes | `nsis`, but its stubs are prebuilt upstream binaries ([pkg L49–L51][nix-nsis]) | yes |
| **pkgbuild / productbuild / hdiutil** | none known (UNVERIFIED) | Apple proprietary (not fetched) | n/a | — | no | no |
| **xar + bomutils** (`.pkg`) | nothing: XAR archive + BOM | xar BSD-3 ([LICENSE][xar-lic]); bomutils GPL-2.0+ ([mkbom.cpp][bom-lic]) | both compatible | — | `xar`, `bomutils` | yes |
| **libdmg-hfsplus** (`.dmg`) | nothing | GPL-3.0 ([README][dmg-lic]) | GPLv3 | — | no | yes |
| **rcodesign** | a signature and ticket: data (inference) | MPL-2.0 ([Cargo.toml][rcodesign-toml]) | "indirect compatibility … all later versions" | — | `rcodesign` ([pkg][nix-rcodesign]) | yes |
| **dpkg-deb** | nothing: ar + tar ([deb(5)][deb5]) | GPL-2+ (nixpkgs meta only, secondary: [package.nix L151][nix-dpkg]) | usable under GPLv3 | — | `dpkg` | yes |
| **rpmbuild** | nothing: lead, signature, header, payload ([format_v4][rpm-fmt]) | "In SPDX terms, the entire code base is licensed GPL-2.0-or-later", with an LGPL alternative for `lib` and `rpmio` ([COPYING L14–L17][rpm-lic]) | usable under GPLv3 | — | `rpm` | yes |
| **AppImage** type2-runtime | the runtime, prepended to every AppImage, statically linked with libfuse 3, squashfuse, zstd, zlib and mimalloc ([Makefile][ai-make]) and built against musl ([LICENSE][ai-lic]); libfuse 3.15.0 is patched before the build ([install-dependencies.sh L24–L28][ai-deps]) | runtime MIT ([LICENSE][ai-lic]); libfuse LGPL-2.1 ([LICENSE][fuse-lic]); squashfuse BSD-2 ([LICENSE][sqfuse-lic]); musl MIT; zstd BSD; mimalloc MIT | all compatible | yes, but LGPL-2.1 §6 applies to the static, patched libfuse: ship its source and the patch | runtime and `appimagetool`: no | yes |
| **Flatpak** (flatpak-builder) | nothing; a bundle is "an ostree static delta" plus metadata, and the runtime only if exported with `--runtime` ([build-bundle][fp-bundle]) | LGPL-2.1 ([COPYING][fpb-lic]) | compatible | — | `flatpak-builder` ([pkg][nix-fpb]) | yes |

**Notes**
- **WiX's OSMF EULA** first appears at v6.0.0. It is absent at v5.0.2 (checked on 2026-11-28 through the GitHub contents API). The EULA "applies only to the Binary Release and does not limit User's ability to … distribute the Software's source code or self-compiled binaries" ([OSMFEULA][wix-osmf]). WiX does not run on Linux; its maintainer wrote "Linux is not supported yet." ([wix#9256][wix-linux]).
- **NSIS.** "ZLIB (the default) uses the deflate algorithm" ([compilerflags.but L52][nsis-zlib]). Keeping the default keeps CPL-1.0 code out of the installer.
- **Signing on Windows.** `osslsigncode` (GPL-3+, in nixpkgs) "can sign and timestamp PE … MSI and APPX files" ([README][osslsigncode]). The certificate is the cost, for Authenticode and for the identity package in [§2.5](#25-the-windows-11-top-level-context-menu). Certificate pricing, and how SmartScreen treats unsigned or new installers, were not researched.
- **Portable glibc for the Linux row (D-05, D-10)** was out of scope for this slice. `nix bundle` defaults to nix-bundle's arx self-extractor, which ships the whole Nix closure ([NixOS/bundlers flake.nix][nix-bundlers]). deb and rpm built by nix still need a glibc-portable binary. Not researched further.

### D-10 smoke rows (proposals)

Each artifact gets a row that installs it on its own OS outside nix, runs the reference command, compares the output byte for byte with the native build's, and uninstalls. The install commands below are proposals; their flags were not checked against documentation.

| Artifact | Runner | Install, then run | Integration check (beyond D-10's byte-identical output) |
|---|---|---|---|
| `.exe` (NSIS) or `.msi` | windows-latest | silent install in user scope | `reg query` the `SystemFileAssociations` verb and `OpenWithProgids`; `netsh advfirewall firewall show rule` if installed per machine |
| `.pkg` / `.dmg` | macos-latest | `installer -pkg`, or mount and copy the `.app` | `lsregister -dump` shows the document types; `spctl --assess` if signed |
| `.deb` | ubuntu-latest | `apt install ./x.deb` | `xdg-mime query default` is untouched; the `.desktop` file validates with `desktop-file-validate` |
| `.rpm` | a Fedora container | `dnf install ./x.rpm` | same as deb |
| AppImage | ubuntu-latest | run it directly (needs FUSE on the runner, UNVERIFIED) | — |
| Flatpak | ubuntu-latest | `flatpak install --user x.flatpak` | the exported `.desktop` file has `MimeType` |

## 6. The verb's UX

The verb process lives from the click until KOReader connects and the transfer ends, up to about a minute.

- **Windows.** The choice is the subsystem ([§2.8](#28-console-gui-subsystem-and-notifications)):
  - **Console exe:** a conhost or Terminal window shows the TUI or plain progress text. **Inference:** closing the window ends the process, which cancels the send. It matches the original README's plan.
  - **GUI-subsystem exe:** no window. Progress goes through a toast (App SDK `AppNotificationManager`, no identity needed) or a tray icon.
  - **Console exe with `consoleAllocationPolicy=detached`:** one binary for both. Needs Windows 11 24H2 or later.
- **macOS.** Through Open With or Services, the `.app` is launched by Launch Services, so a TUI isn't possible without opening Terminal.
  - **No Dock icon.** `LSUIElement` marks "an agent app that runs in the background and doesn't appear in the Dock" ([LSUIElement][ap-uielement]). `LSBackgroundOnly` marks an app that "runs only in the background" ([LSBackgroundOnly][ap-bgonly]).
  - **Notifications.** "The first time your app calls the method, the system prompts the person to authorize" ([requestAuthorization][ap-notif-auth]). That a bare command-line tool can't post them is supported only by forum posts that aren't Apple's: UNVERIFIED.
  - **Services timeout.** It defaults to 30 s, "when a response is required" (archive, [Services properties][ap-services]). **Inference:** a send-only service declares no return types, so the timeout doesn't apply. The provider can also return at once and keep sending.
  - **Progress during a Quick Action or Open With:** no Apple documentation found. UNVERIFIED.
- **Linux.** Whether file-manager verbs open a terminal:
  - **Nemo** runs the command without one unless `Terminal=true` (the default is false).
  - **Dolphin, Thunar and Nautilus** document no terminal option. That they run the command without one is UNVERIFIED.
  - **A terminal on request.** Only Nemo documents a `Terminal=` option ([sample L113–L120][nemo-sample-113]). The Desktop Entry `Terminal` key means "Whether the program runs in a terminal window" ([L672][xs-de-672]).
  - **Progress through notifications.**
    - org.freedesktop.Notifications: `replaces_id` "allows clients to effectively modify the notification while it's active" ([L1012][xs-notif-1012]). `expire_timeout` 0 means "never expire" ([L1062–L1074][xs-notif-1062]).
    - The portal for sandboxed apps updates a notification when the same ID is reused ([portal Notification.xml L49–L58][xdp-notif]).
    - Neither has a standard progress bar.
- **Single-instance handoff ([§2.4](#24-several-selected-files)).** Several processes may start, one per file. The first binds the listener and the discovery responder, and the rest hand over their paths and exit.
  - Linux `%F` and macOS Services pass every file to one process, so the handoff mostly matters on Windows.
  - On Linux, `DBusActivatable=true` makes a second "Open with" call `Open(uris)` on the running process ([L622–L629][xs-de-622], [L1041][xs-de-1041]). File-manager verbs still call `Exec` directly.

## 7. Probes this slice did not run

1. Windows: run a static verb with `MultiSelectModel` unset, `Document` and `Player` on 1, 15, 16 and 100 files, and log each process's argv. Repeat with Send To.
2. Windows: the firewall prompt on first bind, as admin and as a standard user. Record the dialog text and the profile of each rule it creates.
3. Windows: `assoc .<ext>` for the 21 extensions on a clean Windows 11 VM.
4. macOS: Local Network consent for an ad-hoc-signed `.app` that answers a UDP broadcast, and whether the app firewall prompts.
5. macOS: `lsregister -dump` on a clean Mac, to look for privately declared UTIs (docx, mobi, md before 27.0, …).
6. Linux: a Flatpak with `--share=network` binding a TCP listener and receiving a broadcast.

## 8. Not verified

- **Not researched**, though the accepted plan included them:
  - Authenticode and SmartScreen behaviour, and certificate prices.
  - The WSL2 note from the README: inbound LAN traffic reaching a listener inside WSL2.
  - The signing and notarization needs of each macOS verb route (Services, app extension, Quick Action), beyond the general Developer ID rule.
- **Not re-checked by the author:** the msitools licence files on gitlab.gnome.org, which blocked automated fetches. The licence researcher read them.

- **Windows**
  - What `%*`, `%L` and `%V` mean in a verb.
  - Whether Explorer starts one process per file for static verbs.
  - How Send To passes several files.
  - HKCU `SystemFileAssociations`, and HKCU `RegisteredApplications`.
  - The firewall prompt's text, and which profile a prompt-created rule covers.
  - The admin requirement of `INetFwRules::Add`.
  - Which extensions Windows associates natively.
  - That a plain WiX MSI embeds no WiX code.
  - The Windows SDK license.
  - That msix-packaging can pack on Linux.
  - The Delphi RTL license in Inno's stub.
  - The FSF's opinion of the Inno, bzip2 and Pascal Script licenses.
- **macOS**
  - Whether the firewall is off by default.
  - The firewall dialog's wording.
  - That an ad-hoc signature fails "signed by a valid certificate authority".
  - When `setDefaultApplication` prompts.
  - Where Services entries appear in Finder.
  - That app extensions must be sandboxed (forum only).
  - That a Rust app can serve NSServices or Open With through Objective-C bindings.
  - Privately declared UTIs.
  - Progress UI for Quick Actions and Open With apps.
  - Whether a command-line tool can post notifications.
  - What pkgbuild and productbuild embed.
  - The verb's UX.
- **Linux**
  - Whether `--share=network` permits listening and broadcast.
  - Whether `.azw` files sniff as `application/x-mobipocket-ebook`.
  - Whether KIO service menus honour `Terminal=`.
  - Whether `expire_timeout` 0 keeps a notification on screen in GNOME and KDE.
  - Whether ufw is installed on Ubuntu Desktop.
  - Whether firewalld is enabled on Fedora Workstation.
  - Thunar's precedence between the user and system `uca.xml`.
  - Caja.
  - The dpkg licence (from nixpkgs meta only).
  - Whether AppImage runs on GitHub's runners without FUSE.

## References

All documentation URLs were retrieved on 2026-11-28.

[ko-ext-10]: https://github.com/koreader/koreader/blob/afff28b107a7ea4ab5867b5e65dd054987ca1d99/plugins/calibre.koplugin/extensions.lua#L10-L32
[ko-ext-34]: https://github.com/koreader/koreader/blob/afff28b107a7ea4ab5867b5e65dd054987ca1d99/plugins/calibre.koplugin/extensions.lua#L34-L40
[ko-ext-49]: https://github.com/koreader/koreader/blob/afff28b107a7ea4ab5867b5e65dd054987ca1d99/plugins/calibre.koplugin/extensions.lua#L49-L62
[ko-wl-520]: https://github.com/koreader/koreader/blob/afff28b107a7ea4ab5867b5e65dd054987ca1d99/plugins/calibre.koplugin/wireless.lua#L496-L539

[smi]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/freedesktop.org.xml.in
[smi-115]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/freedesktop.org.xml.in#L115
[smi-127]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/freedesktop.org.xml.in#L127
[smi-129]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/freedesktop.org.xml.in#L129-L132
[smi-228]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/freedesktop.org.xml.in#L228
[smi-422]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/freedesktop.org.xml.in#L422
[smi-451]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/freedesktop.org.xml.in#L451
[smi-989]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/freedesktop.org.xml.in#L989
[smi-1033]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/freedesktop.org.xml.in#L1033
[smi-1937]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/freedesktop.org.xml.in#L1937
[smi-1947]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/freedesktop.org.xml.in#L1947
[smi-2223]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/freedesktop.org.xml.in#L2223
[smi-2384]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/freedesktop.org.xml.in#L2384
[smi-3025]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/freedesktop.org.xml.in#L3025
[smi-4291]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/freedesktop.org.xml.in#L4291
[smi-4296]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/freedesktop.org.xml.in#L4296
[smi-4440]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/freedesktop.org.xml.in#L4440
[smi-4950]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/freedesktop.org.xml.in#L4950
[smi-4951]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/freedesktop.org.xml.in#L4951
[smi-5795]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/freedesktop.org.xml.in#L5795
[smi-5813]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/freedesktop.org.xml.in#L5813
[smi-7217]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/freedesktop.org.xml.in#L7217
[smi-7232]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/freedesktop.org.xml.in#L7232
[smi-7986]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/freedesktop.org.xml.in#L7986
[smi-8467]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/freedesktop.org.xml.in#L8467
[smi-8600]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/freedesktop.org.xml.in#L8600
[smi-9600]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/freedesktop.org.xml.in#L9600

[ms-appreg]: https://learn.microsoft.com/en-us/windows/win32/shell/app-registration
[ms-verbs-bp]: https://learn.microsoft.com/en-us/windows/win32/shell/verbs-best-practices
[ms-fa-verbs]: https://learn.microsoft.com/en-us/windows/win32/shell/fa-verbs
[ms-fa-types]: https://learn.microsoft.com/en-us/windows/win32/shell/fa-file-types
[ms-hkcr]: https://learn.microsoft.com/en-us/windows/win32/sysinfo/hkey-classes-root-key
[ms-hkcr-merge]: https://learn.microsoft.com/en-us/windows/win32/sysinfo/merged-view-of-hkey-classes-root
[ms-openwith]: https://learn.microsoft.com/en-us/windows/win32/shell/how-to-include-an-application-on-the-open-with-dialog-box
[ms-defprog]: https://learn.microsoft.com/en-us/windows/win32/shell/default-programs
[ms-defaults8]: https://learn.microsoft.com/en-us/windows/win32/shell/vista-managing-defaults
[ms-setappdefault]: https://learn.microsoft.com/en-us/windows/win32/api/shobjidl_core/nf-shobjidl_core-iapplicationassociationregistration-setappasdefault
[ms-ctxmenu]: https://learn.microsoft.com/en-us/windows/win32/shell/context-menu-handlers
[ms-shortcut-choose]: https://learn.microsoft.com/en-us/windows/win32/shell/shortcut-choose-method
[ms-win11menu]: https://learn.microsoft.com/en-us/windows/apps/desktop/modernize/integrate-packaged-app-with-file-explorer
[ms-fecm]: https://learn.microsoft.com/en-us/uwp/schemas/appxpackage/uapmanifestschema/element-desktop4-fileexplorercontextmenus
[ms-identity]: https://learn.microsoft.com/en-us/windows/apps/desktop/modernize/grant-identity-to-nonpackaged-apps
[ms-blog-win11]: https://blogs.windows.com/windowsdeveloper/2021/07/19/extending-the-context-menu-and-share-dialog-in-windows-11/
[ms-fw-rules]: https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/rules
[ms-fw]: https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/
[ms-fw-configure]: https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/configure
[ms-netsh]: https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/netsh-advfirewall-firewall-control-firewall-behavior
[ms-fw-com]: https://learn.microsoft.com/en-us/previous-versions/windows/desktop/ics/set-up-processes
[ms-inetfwrule]: https://learn.microsoft.com/en-us/windows/win32/api/netfw/nn-netfw-inetfwrule
[ms-fw-unicast]: https://learn.microsoft.com/en-us/windows/win32/api/netfw/nf-netfw-inetfwpolicy2-put_unicastresponsestomulticastbroadcastdisabled
[ms-console]: https://learn.microsoft.com/en-us/windows/console/creation-of-a-console
[ms-subsystem]: https://learn.microsoft.com/en-us/cpp/build/reference/subsystem-specify-subsystem?view=msvc-170
[ms-console-policy]: https://learn.microsoft.com/en-us/windows/console/console-allocation-policy
[ms-terminal]: https://learn.microsoft.com/en-us/windows/terminal/install
[ms-notif]: https://learn.microsoft.com/en-us/windows/apps/develop/notifications/
[ms-notif-console]: https://learn.microsoft.com/en-us/windows/apps/develop/notifications/app-notifications/app-notifications-console
[ms-toast-aumid]: https://learn.microsoft.com/en-us/windows/win32/shell/enable-desktop-toast-with-appusermodelid
[ms-msix]: https://learn.microsoft.com/en-us/windows/msix/overview

[ap-rank]: https://developer.apple.com/documentation/bundleresources/information-property-list/cfbundledocumenttypes/lshandlerrank
[ap-cfkeys]: https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html
[ap-ls]: https://developer.apple.com/library/archive/documentation/Carbon/Conceptual/LaunchServicesConcepts/LSCConcepts/LSCConcepts.html
[ap-open]: https://developer.apple.com/documentation/appkit/nsapplicationdelegate/application(_:open:)
[ap-changeall]: https://support.apple.com/en-us/guide/mac-help/mh35597/mac
[ap-setdefault]: https://developer.apple.com/documentation/appkit/nsworkspace/setdefaultapplication(at:toopen:completion:)
[ut-define]: https://developer.apple.com/documentation/uniformtypeidentifiers/defining-file-and-data-types-for-your-app
[ut-epub]: https://developer.apple.com/documentation/uniformtypeidentifiers/uttype-swift.struct/epub
[ut-md]: https://developer.apple.com/documentation/uniformtypeidentifiers/uttype-swift.struct/markdown
[ut-legacy]: https://developer.apple.com/library/archive/documentation/Miscellaneous/Reference/UTIRef/Articles/System-DeclaredUniformTypeIdentifiers.html
[ap-shortcuts-qa]: https://support.apple.com/en-us/guide/shortcuts-mac/apd163eb9f95/mac
[ap-automator-qa]: https://support.apple.com/en-us/guide/automator/aut7cac58839/mac
[ap-services]: https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/SysServices/Articles/properties.html
[ap-findersync]: https://developer.apple.com/library/archive/documentation/General/Conceptual/ExtensibilityPG/Finder.html
[ap-share]: https://developer.apple.com/library/archive/documentation/General/Conceptual/ExtensibilityPG/Share.html
[ap-appex]: https://developer.apple.com/library/archive/documentation/General/Conceptual/ExtensibilityPG/ExtensionCreation.html
[ap-forum-sandbox]: https://developer.apple.com/forums/thread/738407
[ap-uielement]: https://developer.apple.com/documentation/bundleresources/information-property-list/lsuielement
[ap-bgonly]: https://developer.apple.com/documentation/bundleresources/information-property-list/lsbackgroundonly
[ap-notif-auth]: https://developer.apple.com/documentation/usernotifications/unusernotificationcenter/requestauthorization(options:completionhandler:)
[ap-fw]: https://support.apple.com/en-us/guide/mac-help/mh34041/mac
[ap-fw-opts]: https://support.apple.com/en-us/guide/mac-help/mh11783/mac
[ap-tn3179]: https://developer.apple.com/documentation/technotes/tn3179-understanding-local-network-privacy
[ap-sequoia]: https://developer.apple.com/news/?id=saqachfa
[ap-openanyway]: https://support.apple.com/en-us/guide/mac-help/mh40616/15.0/mac/15.0
[ap-notarize]: https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution
[ap-devid]: https://developer.apple.com/developer-id/
[ap-cost]: https://developer.apple.com/programs/whats-included/
[ap-notaryapi]: https://developer.apple.com/documentation/notaryapi
[ap-xcode-sla]: https://www.apple.com/legal/sla/docs/xcode.pdf
[rs-tiers]: https://doc.rust-lang.org/rustc/platform-support.html
[rs-darwin]: https://doc.rust-lang.org/rustc/platform-support/apple-darwin.html
[osxcross-sdk]: https://github.com/tpoechtrager/osxcross/blob/4c10d140fc2a716371cc3e74ad7b1390fc28be0b/README.SDK.md
[nix-darwin-cross]: https://github.com/NixOS/nixpkgs/blob/9f32afd6a7377564024100b6b074bbe4453ba1c2/doc/stdenv/platform-notes.chapter.md

[xs-de-693]: https://gitlab.freedesktop.org/xdg/xdg-specs/-/blob/1bea4ad22ec1a3b596b51cdb2b8302df9f60dcf8/desktop-entry/desktop-entry-spec.xml#L693-L695
[xs-de-891]: https://gitlab.freedesktop.org/xdg/xdg-specs/-/blob/1bea4ad22ec1a3b596b51cdb2b8302df9f60dcf8/desktop-entry/desktop-entry-spec.xml#L891
[xs-de-905]: https://gitlab.freedesktop.org/xdg/xdg-specs/-/blob/1bea4ad22ec1a3b596b51cdb2b8302df9f60dcf8/desktop-entry/desktop-entry-spec.xml#L905-L908
[xs-de-1129]: https://gitlab.freedesktop.org/xdg/xdg-specs/-/blob/1bea4ad22ec1a3b596b51cdb2b8302df9f60dcf8/desktop-entry/desktop-entry-spec.xml#L1129-L1132
[xs-de-1134]: https://gitlab.freedesktop.org/xdg/xdg-specs/-/blob/1bea4ad22ec1a3b596b51cdb2b8302df9f60dcf8/desktop-entry/desktop-entry-spec.xml#L1134-L1194
[xs-bd-138]: https://gitlab.freedesktop.org/xdg/xdg-specs/-/blob/1bea4ad22ec1a3b596b51cdb2b8302df9f60dcf8/basedir/basedir-spec.xml#L138-L139
[xs-menu-2307]: https://gitlab.freedesktop.org/xdg/xdg-specs/-/blob/1bea4ad22ec1a3b596b51cdb2b8302df9f60dcf8/menu/menu-spec.xml#L2307-L2314
[xs-ma-49]: https://gitlab.freedesktop.org/xdg/xdg-specs/-/blob/1bea4ad22ec1a3b596b51cdb2b8302df9f60dcf8/mime-apps/mime-apps-spec.xml#L49
[xs-ma-104]: https://gitlab.freedesktop.org/xdg/xdg-specs/-/blob/1bea4ad22ec1a3b596b51cdb2b8302df9f60dcf8/mime-apps/mime-apps-spec.xml#L104
[xs-de-622]: https://gitlab.freedesktop.org/xdg/xdg-specs/-/blob/1bea4ad22ec1a3b596b51cdb2b8302df9f60dcf8/desktop-entry/desktop-entry-spec.xml#L622-L629
[xs-de-672]: https://gitlab.freedesktop.org/xdg/xdg-specs/-/blob/1bea4ad22ec1a3b596b51cdb2b8302df9f60dcf8/desktop-entry/desktop-entry-spec.xml#L672-L674
[xs-de-1041]: https://gitlab.freedesktop.org/xdg/xdg-specs/-/blob/1bea4ad22ec1a3b596b51cdb2b8302df9f60dcf8/desktop-entry/desktop-entry-spec.xml#L1041-L1042
[xs-notif-1062]: https://gitlab.freedesktop.org/xdg/xdg-specs/-/blob/1bea4ad22ec1a3b596b51cdb2b8302df9f60dcf8/notification/notification-spec.xml#L1062-L1074
[xdp-notif]: https://github.com/flatpak/xdg-desktop-portal/blob/d9545dd05465c2a63c5364a58ac338d62d85e836/data/org.freedesktop.portal.Notification.xml#L49-L58
[nemo-sample-113]: https://github.com/linuxmint/nemo/blob/f722aacc8e852e74495280e6d4b88f3beb79328a/files/usr/share/nemo/actions/sample.nemo_action#L113-L120
[smi-spec-915]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/shared-mime-info-spec.xml#L915-L919
[smi-4301]: https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/1471f0ceb5da3384b82af06a34dc73215406aebf/data/freedesktop.org.xml.in#L4301-L4302
[xs-notif-1012]: https://gitlab.freedesktop.org/xdg/xdg-specs/-/blob/1bea4ad22ec1a3b596b51cdb2b8302df9f60dcf8/notification/notification-spec.xml#L1012-L1015
[xu-127]: https://gitlab.freedesktop.org/xdg/xdg-utils/-/blob/e6236d667c4fdbb5f86bb13feea2193e399448b9/scripts/desc/xdg-mime.xml#L127-L139
[xu-154]: https://gitlab.freedesktop.org/xdg/xdg-utils/-/blob/e6236d667c4fdbb5f86bb13feea2193e399448b9/scripts/desc/xdg-mime.xml#L154-L155
[dfu-man]: https://gitlab.freedesktop.org/xdg/desktop-file-utils/-/blob/495012ddb82b1b97d4c80b51b95aa00eb07655e0/man/update-desktop-database.1#L12-L13
[kde-sm-22]: https://invent.kde.org/documentation/develop-kde-org/-/blob/3e983147c831e5b456bb236b0f08962e4037a7f9/content/docs/apps/dolphin/service-menus/_index.md#L22-L35
[kde-sm-146]: https://invent.kde.org/documentation/develop-kde-org/-/blob/3e983147c831e5b456bb236b0f08962e4037a7f9/content/docs/apps/dolphin/service-menus/_index.md#L146
[nemo-597]: https://github.com/linuxmint/nemo/blob/f722aacc8e852e74495280e6d4b88f3beb79328a/libnemo-private/nemo-action-manager.c#L597
[nemo-sample-19]: https://github.com/linuxmint/nemo/blob/f722aacc8e852e74495280e6d4b88f3beb79328a/files/usr/share/nemo/actions/sample.nemo_action#L19-L20
[nemo-sample-48]: https://github.com/linuxmint/nemo/blob/f722aacc8e852e74495280e6d4b88f3beb79328a/files/usr/share/nemo/actions/sample.nemo_action#L48-L51
[nemo-sample-60]: https://github.com/linuxmint/nemo/blob/f722aacc8e852e74495280e6d4b88f3beb79328a/files/usr/share/nemo/actions/sample.nemo_action#L60-L66
[thu-253]: https://gitlab.xfce.org/xfce/thunar/-/blob/a100dca51f002ed78fa0ae0f22e1688d9b91cffa/thunar-uca/thunar-uca-model.c#L253
[thu-uca]: https://gitlab.xfce.org/xfce/thunar/-/blob/a100dca51f002ed78fa0ae0f22e1688d9b91cffa/thunar-uca/uca.xml.in#L5
[thu-readme]: https://gitlab.xfce.org/xfce/thunar/-/blob/a100dca51f002ed78fa0ae0f22e1688d9b91cffa/thunar-uca/uca-README.md#L16-L17
[nau-125]: https://gitlab.gnome.org/GNOME/nautilus/-/blob/32809e18d5a76e91045627c5eed9b55d769b9509/src/nautilus-file-utilities.c#L125
[nau-5108]: https://gitlab.gnome.org/GNOME/nautilus/-/blob/32809e18d5a76e91045627c5eed9b55d769b9509/src/nautilus-files-view.c#L5108
[gud-73]: https://gitlab.gnome.org/GNOME/gnome-user-docs/-/blob/532a33de7e38797190c29c69b2a4c2fa42658c96/gnome-help/C/nautilus-behavior.page#L73-L77
[npy-17]: https://gitlab.gnome.org/GNOME/nautilus-python/-/blob/17e7edf4d01bc43d0d550c5013d45659ac752cab/README.md#L17-L19
[fpd-85]: https://github.com/flatpak/flatpak-docs/blob/1017976c15fe847c48603de9301d873aeb77b197/docs/sandbox-permissions.rst#L85
[fpd-conv-183]: https://github.com/flatpak/flatpak-docs/blob/1017976c15fe847c48603de9301d873aeb77b197/docs/conventions.rst#L183-L192
[fp-run-406]: https://github.com/flatpak/flatpak/blob/ee9f87b056381f36935c0a208549e8053f0a1fc8/common/flatpak-run.c#L406-L410
[fp-run-doc-892]: https://github.com/flatpak/flatpak/blob/ee9f87b056381f36935c0a208549e8053f0a1fc8/doc/flatpak-run.xml#L892-L897
[fp-dir-8955]: https://github.com/flatpak/flatpak/blob/ee9f87b056381f36935c0a208549e8053f0a1fc8/common/flatpak-dir.c#L8955-L8973
[fp-dir-9304]: https://github.com/flatpak/flatpak/blob/ee9f87b056381f36935c0a208549e8053f0a1fc8/common/flatpak-dir.c#L9304-L9311
[fp-dir-404]: https://github.com/flatpak/flatpak/blob/ee9f87b056381f36935c0a208549e8053f0a1fc8/common/flatpak-dir.c#L404-L409
[usd-fw]: https://github.com/canonical/ubuntu-server-documentation/blob/8b5d700d9008122147dce1b5479f8f85bdf791de/docs/how-to/security/firewalls.md#L16-L18
[ubuntu-seed]: https://git.launchpad.net/~ubuntu-core-dev/ubuntu-seeds/+git/platform/tree/standard?id=b687e970f67b79533993423e08c5665a86a62ff0#n85
[fedfw-zone]: https://src.fedoraproject.org/rpms/firewalld/blob/3fe82b7aded61c84813926df7a2737d3a6ad8c5c/f/FedoraWorkstation.xml#_8
[fedfw-spec-180]: https://src.fedoraproject.org/rpms/firewalld/blob/3fe82b7aded61c84813926df7a2737d3a6ad8c5c/f/firewalld.spec#_180
[fedfw-spec-224]: https://src.fedoraproject.org/rpms/firewalld/blob/3fe82b7aded61c84813926df7a2737d3a6ad8c5c/f/firewalld.spec#_224

[fsf]: https://www.gnu.org/licenses/license-list.html
[fsf-aggregate]: https://www.gnu.org/licenses/gpl-faq.html#MereAggregation
[fsf-output]: https://www.gnu.org/licenses/gpl-faq.html#GPLOutput
[wix-lic]: https://github.com/wixtoolset/wix/blob/ea0b414562f5b78bf2e2e1a78b058fbcfb378d67/LICENSE.TXT
[wix-osmf]: https://github.com/wixtoolset/wix/blob/ea0b414562f5b78bf2e2e1a78b058fbcfb378d67/OSMFEULA.txt
[wix-stub]: https://github.com/wixtoolset/wix/blob/ea0b414562f5b78bf2e2e1a78b058fbcfb378d67/src/burn/stub/stub.cpp
[wix-util]: https://github.com/wixtoolset/wix/blob/ea0b414562f5b78bf2e2e1a78b058fbcfb378d67/src/ext/Util/wixlib/UtilExtension_Platform.wxi#L8
[wix-ui]: https://github.com/wixtoolset/wix/blob/ea0b414562f5b78bf2e2e1a78b058fbcfb378d67/src/ext/UI/wixlib/Common_Platform.wxi#L8-L12
[wix-linux]: https://github.com/wixtoolset/issues/issues/9256
[wixl-ui]: https://gitlab.gnome.org/GNOME/msitools/-/blob/fa7662a9fb5d2c5e93c9710c68f1a7f03affcfe8/data/ext/ui/LICENSE.txt
[wixl-lic]: https://gitlab.gnome.org/GNOME/msitools/-/blob/fa7662a9fb5d2c5e93c9710c68f1a7f03affcfe8/copyright
[nix-msitools]: https://github.com/NixOS/nixpkgs/blob/56b5196a7e7a7c992ba022a8f88f91cc0c7d5254/pkgs/by-name/ms/msitools/package.nix#L74-L80
[msix-lic]: https://github.com/microsoft/msix-packaging/blob/25a65f5c1690930813bcc10cdf1d59fa865f2bb1/LICENSE
[inno-sbom]: https://github.com/jrsoftware/issrc/blob/dfb8c9d5c9926413190ab68923bcd9eecbe448b4/SBOM.spdx.json
[inno-lic]: https://github.com/jrsoftware/issrc/blob/dfb8c9d5c9926413190ab68923bcd9eecbe448b4/license.txt
[nsis-scons]: https://github.com/kichik/nsis/blob/a96303eae3115221471bb127fa916a13d8bf9ecd/SConstruct#L5-L8
[nsis-lic]: https://github.com/kichik/nsis/blob/a96303eae3115221471bb127fa916a13d8bf9ecd/COPYING
[nsis-zlib]: https://github.com/kichik/nsis/blob/a96303eae3115221471bb127fa916a13d8bf9ecd/Docs/src/compilerflags.but#L52
[nix-nsis]: https://github.com/NixOS/nixpkgs/blob/56b5196a7e7a7c992ba022a8f88f91cc0c7d5254/pkgs/by-name/ns/nsis/package.nix#L49-L51
[osslsigncode]: https://github.com/mtrojnar/osslsigncode/blob/8cdb811d04caa64db9cae2403f12458569a9daa0/README.md#L26
[xar-lic]: https://github.com/apple-oss-distributions/xar/blob/3efbc308e3699a4ab8258fd769f5853bae91a2dc/xar/LICENSE
[bom-lic]: https://github.com/hogliux/bomutils/blob/c247002e2f49878bab32dd0fcf805810ae0992cb/src/mkbom.cpp
[dmg-lic]: https://github.com/planetbeing/libdmg-hfsplus/blob/7ac55ec64c96f7800d9818ce64c79670e7f02b67/README.markdown
[rcodesign-readme]: https://github.com/indygreg/apple-platform-rs/blob/0ebbd2ef3b96d5adccc30b1cad4deea38cd735c4/apple-codesign/README.md#L6-L16
[ap-services-provide]: https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/SysServices/Articles/providing.html
[fp-dir-324]: https://github.com/flatpak/flatpak/blob/ee9f87b056381f36935c0a208549e8053f0a1fc8/common/flatpak-dir.c#L324
[ai-deps]: https://github.com/AppImage/type2-runtime/blob/fedfad51acc2860b2916a1eef32ba4a500ff31ef/scripts/common/install-dependencies.sh#L24-L28
[nsis-lzma-exc]: https://github.com/kichik/nsis/blob/a96303eae3115221471bb127fa916a13d8bf9ecd/COPYING#L141-L144
[nix-dpkg]: https://github.com/NixOS/nixpkgs/blob/56b5196a7e7a7c992ba022a8f88f91cc0c7d5254/pkgs/by-name/dp/dpkg/package.nix#L151
[rcodesign-toml]: https://github.com/indygreg/apple-platform-rs/blob/0ebbd2ef3b96d5adccc30b1cad4deea38cd735c4/apple-codesign/Cargo.toml#L7
[nix-rcodesign]: https://github.com/NixOS/nixpkgs/blob/56b5196a7e7a7c992ba022a8f88f91cc0c7d5254/pkgs/by-name/rc/rcodesign/package.nix#L74
[deb5]: https://manpages.debian.org/unstable/dpkg-dev/deb.5.en.html
[rpm-fmt]: https://github.com/rpm-software-management/rpm/blob/7c4768a92e349c03d65eabc8ebde97faa83a756c/docs/manual/format_v4.md
[rpm-lic]: https://github.com/rpm-software-management/rpm/blob/7c4768a92e349c03d65eabc8ebde97faa83a756c/COPYING#L14-L17
[ai-make]: https://github.com/AppImage/type2-runtime/blob/fedfad51acc2860b2916a1eef32ba4a500ff31ef/src/runtime/Makefile
[ai-lic]: https://github.com/AppImage/type2-runtime/blob/fedfad51acc2860b2916a1eef32ba4a500ff31ef/LICENSE
[fuse-lic]: https://github.com/libfuse/libfuse/blob/6d08472ea47db895748d5ca7d3daf032c3fefcf8/LICENSE
[sqfuse-lic]: https://github.com/vasi/squashfuse/blob/775b4cc72ab47641637897f11ce0da15d5c1f115/LICENSE
[fp-bundle]: https://github.com/flatpak/flatpak/blob/ee9f87b056381f36935c0a208549e8053f0a1fc8/doc/flatpak-build-bundle.xml
[fpb-lic]: https://github.com/flatpak/flatpak-builder/blob/bd35975d1b089960251809a5bec738ded3cd6f46/COPYING
[nix-fpb]: https://github.com/NixOS/nixpkgs/blob/56b5196a7e7a7c992ba022a8f88f91cc0c7d5254/pkgs/by-name/fl/flatpak-builder/package.nix#L166
[nix-bundlers]: https://github.com/NixOS/bundlers/blob/6280d8d15df60a63548a057130ac7fb5b5106c8b/flake.nix
