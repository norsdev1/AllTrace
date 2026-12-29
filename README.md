# AllTrace

**English** · [Türkçe](README.tr.md)

AllTrace is an all-in-one Windows trace viewer. One scan reads what Windows records about programs, files and devices (Prefetch, BAM, Amcache, ShimCache, UserAssist, SRUM, USN Journal, MFT, Jump Lists, ShellBags, browsers, event logs and more) and puts what deserves a closer look at the top.

https://github.com/user-attachments/assets/39d6bdd7-646d-4700-903f-43460817b6ad

It is made for forensics and for manual PC checks (screenshare) in FiveM and other games.

made by [Nors](https://github.com/norsdev1)

## Use
Run `AllTrace.exe` and press **Start the scan**. Windows asks for administrator rights, because most traces can only be read with them. It needs Windows 10 or 11, 64-bit, and nothing else.

- It only reads: it changes, deletes and uploads nothing.
- Only the Tools page and the VirusTotal lookup (hash only) use the internet, and only when you click them.
- The program is not signed, so Windows SmartScreen can warn at the first start: **More info**, then **Run anyway**.

A finding is a reason to look closer, not proof. Updates, tweak programs and cleaners also leave such signs.

## Pages
| Group | Pages |
|---|---|
| Start | **Dashboard**: scan, ranked findings, facts about the PC, report to copy |
| Execution | **Timeline** (everything in order of time), **Prefetch**, **BAM**, **Amcache**, **ShimCache**, **UserAssist**, **SRUM**, **Activities**, **Paths** (every program path with all its sources) |
| Files | **Journal**, **Everything** (find files by name), **Recovery** (deleted files, content can be saved), **Jump Lists**, **ShellBags**, **Downloads**, **Browser History** |
| System | **Event Logs**, **PowerShell**, **Registry**, **Autoruns**, **Processes**, **Network** (DNS cache, connections, hosts file), **Drivers** (loaded now), **Devices**, **Sysmon**, **Crashes** |
| Extras | **Tools** (downloads the programs of a manual check), **Mem Filter** (text in the memory of a process, or a saved strings file) |

Pages with a **Bypass** button also check whether the trace was cleared, changed or turned off. The number on the button is the number of failed checks.

## In a list
- Filters show how many rows they match and can be combined. Click a column to sort, drag its edge to resize it.
- Search looks in all values; `;` separates several words. **Everything** and **Recovery** also know `ext:exe`, `path:downloads`, `after:2026-01-31` and `*` `?`.
- Click a row to see its details. Click a value to copy it; mark text on the right and press Ctrl+C, or use the copy buttons.
- The box above the text searches in it (`Enter` next, `Shift+Enter` previous); in the hex view it finds words, two-byte text and bytes such as `4D 5A`.
- Right-click a row to copy it, open its folder, look its hash up on VirusTotal, or find it on another page. In **Journal** you can see the whole history of a file, in **Recovery** you can save the content.

| Key | Does |
|---|---|
| `F5` | reads the page again |
| `Ctrl+F` | searches |
| `Enter` | opens or closes the details |
| `Ctrl+C` | copies the row or the marked text |
| `Ctrl+B` | closes or opens the sidebar |

## Settings
- **Theme**: Dark, Light, Black, Midnight, Gray. **Accent**: nine colours.
- **Language**: English or Turkish, also with the **TR / EN** buttons at the bottom of the sidebar.
- **Sidebar**: stays wide, or opens when the mouse is over it.
- **Unpack downloads**: unpacks the .zip files of the Tools page into their own folder.
- **Guide**: a tour of all pages, and a short explanation for each page.

## Privacy
**Mem Filter** never reads browsers, chat programs, password managers or games. **Activities** shows that something was copied, not what.
