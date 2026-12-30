# Topa user guide

**English** · [한국어](guide.ko.md) · [日本語](guide.ja.md) · [Back to the main page](../README.md)

## 1. First run

1. Check the folders on the welcome screen. Documents, Desktop and Downloads are selected to begin with.
2. Press **Start**.
3. Start searching. File names are ready first, and contents follow as each document is read. **Index status** at the lower left shows the progress.

To add a folder or a shared network folder later, go to **Settings > Folders to search**.

## 2. Search

Type any word you remember. You don't need to press Enter.

| Type this | To find |
|---|---|
| `warranty` | Names, folders and documents containing the word |
| `last year excel` | Spreadsheets changed last year. `this year`, `this week`, `pdf`, `powerpoint` also work |
| `"budget cut"` | Words that appear right next to each other |
| `contract -draft` | Results without "draft" |
| `contract OR quote` | Results with either word. Type `OR` in capitals |
| `*.dwg` | Names with this pattern. `*` stands for any text |
| `ext:pdf,docx` | Only these file extensions |
| `path:hr` | Only locations containing "hr" |
| `author:kim` | Only documents whose author contains "kim". You can also click the author in the preview |
| `date:2025-03` | Files changed then. `date:2024..2025`, `date:>=2025-03` and `date:today` also work |
| `size:>10MB` | Files of that size. `size:1mb..5mb` also works |

When Topa reads a word as a filter, it says so above the results. If you meant the word itself, choose **Search exact words**.

## 3. Two views

![Content view](../media/content-en.png)

**Content** (Ctrl+1) shows the matching sentence and a preview. Use it when you remember what a document said.

![List view](../media/list-en.png)

**List** (Ctrl+2) shows one line per file. Use it when you know the name. Click a column heading to sort. Drag the line between headings to resize the columns, or double-click it to reset them.

Narrow the results with the types on the left, or with **Date** and **Location** at the top. Identical copies are grouped, and **3 copies** shows where each one is.

## 4. Work with results

Double-click to open. Right-click for more: open the folder, copy, rename, or move to the Recycle Bin. You can also drag a result into an email.

| Key | Action |
|---|---|
| ↓ ↑ | Move through the results |
| Enter | Open the document, or go into the folder |
| Ctrl+Enter | Show in Explorer |
| Ctrl+C / Ctrl+Shift+C | Copy the file / copy its path |
| F3 / Shift+F3 | Next / previous match in the preview |
| Ctrl+F | Find inside the previewed document |
| F2 / Delete | Rename / move to the Recycle Bin |
| Alt+← / Alt+↑ | Go back / up one folder |
| Esc | Clear the search |
| F1 | See every shortcut |

**Ctrl+Shift+Space** opens Topa from anywhere. If another app uses it, choose a different one in Settings.

## 5. Settings worth knowing

- **Folders to skip:** leaves out folders inside the ones you search.
- **Find every file by name:** adds programs, system files and everything else to the List view. It uses about 200 MB more memory for 5 million files.
- **Language:** English, Korean or Japanese. Topa restarts to apply it.
- **Keep indexing after the window is closed:** Topa stays at the right of the taskbar. Right-click its icon to quit.
- **Updates:** press **Check now**, or turn on the daily check.

## 6. When something isn't found

1. Open **Index status**. If documents are still being read, wait a little.
2. Look under **Unreadable documents**. Password-protected, damaged and scanned documents can be found by name only.
3. Check that the folder is in **Settings > Folders to search**.
4. If a filter is active above the results, choose **Search exact words**.

Still missing? [Tell us](https://github.com/shincad/topa-search/issues) the file type and what you typed. Please don't attach confidential documents.

## 7. Remove Topa

Go to Windows **Settings > Apps > Installed apps** and uninstall Topa. It asks whether to delete the index and settings as well. Your documents are not touched.
