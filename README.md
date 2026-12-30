<div align="center">

**English** · [한국어](README.ko.md) · [日本語](README.ja.md)

# Topa

**Find files by name, and by what's written inside.**

A free document search app for Windows. No account, no cloud.

[**Download for Windows**](https://github.com/shincad/topa-search/releases/latest) · [User guide](docs/guide.en.md) · [Watch the 30-second video](media/topa-en.mp4)

![Typing a word in Topa and getting the documents that contain it](media/topa-en.gif)

</div>

## Why

You remember a word from the contract, but not what the file was called. File name search can't help, and opening documents one by one takes all afternoon.

Topa puts both searches in one box. Type a word and you get matching file names, folders, and the sentence inside each document where the word appears.

*Topa* comes from the Korean word 톺아보다: to go through something bit by bit until you find it.

## What it does

| | |
|---|---|
| **Names and contents together** | Results appear as you type, with the matching sentence and a preview |
| **Plain-word filters** | `last year excel` shows last year's spreadsheets |
| **A list view, too** | Name, location, date, type and size, one line per file |
| **Search syntax when you want it** | `"exact phrase"`, `-exclude`, `*.dwg`, `ext:pdf,docx`, `path:hr`, `contract OR quote`, `date:2025`, `size:>10MB`, `author:kim` |
| **Work from the results** | Open, preview, copy, drag into an email, rename, move to the Recycle Bin |
| **Keeps up by itself** | Edited, moved and deleted files are picked up while Topa is running |

![Results with a preview](media/content-en.png)

<details>
<summary>More screenshots</summary>

![Plain-word filters](media/words-en.png)
![List view](media/list-en.png)
![Dark mode](media/dark-en.png)

</details>

### File types

| Name and contents | Name only |
|---|---|
| PDF, Word (`.docx`, `.doc`, `.rtf`), Excel (`.xlsx`, `.xls`), PowerPoint (`.pptx`), Hangul (`.hwp`, `.hwpx`), web pages (`.html`, `.mht`), text (`.txt`, `.csv`, `.md`) | Scanned images, password-protected files |

You can also turn on a setting that finds every file on your PC by name, not just documents.

## How is this different from Windows Search?

Windows Search looks inside documents too. If it already works well for you, you may not need Topa. We compared the two on one Windows 11 PC (Korean) with about 30 made-up documents.

- **Only Topa found:** text in `.hwp`, `.hwpx` and `.md` files, `12,500` when searching for `12500`, and letters in the middle of an English word. Windows Search may read HWP files too, depending on what's installed.
- **Both found:** text in Word, Excel, PowerPoint, PDF, text and web page files, documents by author, `OR` and exclusions, and date and type filters.
- **How results look:** Topa shows the matching sentence in each result, with a preview that jumps between matches.

## Your documents stay on your PC

- The index is stored in `%LOCALAPPDATA%\Topa` on your own PC. It contains text from your documents, so treat it like the documents themselves.
- Topa never sends your documents, searches or file names anywhere.
- The only time it goes online is to look for a new version on GitHub. That happens when you press the button, or once a day if you turn it on. It is off by default.
- Your original documents are only read, never changed. Renaming and deleting happen only when you ask.

## Install

1. Download `Topa-x.y.z-setup.exe` from [Releases](https://github.com/shincad/topa-search/releases/latest) and run it.
2. If Windows shows "Windows protected your PC", choose **More info**, then **Run anyway**.
3. Choose **Install**. You don't need administrator rights.
4. Check the folders to read and press **Start**.

Requires 64-bit Windows 10 (1809 or later) or Windows 11, and about 260 MB of disk space plus the index.

<details>
<summary><b>Why does Windows show a warning?</b></summary>

The app isn't code-signed yet, because certificates cost money every year. Windows warns about any unsigned app that few people have downloaded.

You can check that your copy is the original. In PowerShell, run:

```powershell
Get-FileHash .\Topa-x.y.z-setup.exe
```

Compare the result with the SHA-256 on the release page. If they differ, delete the file. You never need to turn off your antivirus.

</details>

## Good to know

- **Is it faster than Everything?** For names alone, no. Everything is excellent at that. With millions of files, Topa's list view can take 0.2 to 1.5 seconds. What Topa adds is searching names and contents together.
- **How long does the first run take?** Names are searchable right away. On the developer's PC, reading 600 mixed documents took about 30 seconds. You can search while it reads.
- **How much memory does it use?** It depends on how many files you have. On a PC with millions of files and "every file" turned on, it was about 830 MB.
- **Does it use AI?** No. It finds the words you type. It doesn't write answers or summaries.
- **Is it open source?** No. It's free, including at work, but the source is private. See [LICENSE](LICENSE.txt).

## Feedback

Found a problem, or a file it should have found? [Open an issue](https://github.com/shincad/topa-search/issues) in English, Korean or Japanese. Please don't attach confidential documents.
