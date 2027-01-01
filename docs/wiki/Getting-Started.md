New to this? paste-image-file needs nothing you do not already have on a supported Windows. Do these in order.

## 1. Check your Windows

You need Windows 10 version 1809 or later, or Windows 11. Press **Win+R**, type `winver` and press Enter. The window shows the version. macOS and Linux are not supported: the tool adds an entry to the Windows Explorer menu.

## 2. Check PowerShell

Windows PowerShell 5.1 comes with every supported Windows, so there is nothing to install. To check, open the Start menu, type `PowerShell`, open **Windows PowerShell** and run:

```powershell
$PSVersionTable.PSVersion
```

The `Major` column says `5` and `Minor` says `1`. PowerShell 7 also works but is not needed. You do not need administrator rights at any step.

## 3. Get the files

Either install Git ([git-scm.com/download/win](https://git-scm.com/download/win)) and run:

```powershell
git clone https://github.com/m4bwav/paste-image-file.git
cd paste-image-file
```

or, without Git, open <https://github.com/m4bwav/paste-image-file>, choose **Code > Download ZIP**, extract it, open the extracted folder in Explorer, click the address bar, type `powershell` and press Enter. A ZIP download also needs this once, so Windows does not warn about internet files:

```powershell
Get-ChildItem -Recurse *.ps1 | Unblock-File
```

## 4. Run the installer

```powershell
powershell -ExecutionPolicy Bypass -File .\src\Install-PasteImageMenu.ps1
```

It prints `Menu entries added. They run: <path>`. The full details, updating and uninstalling are on [Installation](Installation).

## 5. Try it

Copy an image in your browser (right-click it, **Copy image**), then right-click a folder in Explorer and choose **Paste image file into**. On Windows 11 the entry is under **Show more options**, or hold Shift while you right-click. A `clipboard_<date>_<time>.png` appears in the folder.

Stuck? See [Troubleshooting](Troubleshooting).
