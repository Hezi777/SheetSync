# Development

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite dev server (browser preview only) |
| `npm run build` | Build `src/sheetsync/ui/dist` for PyWebView |
| `python -m compileall src scripts` | Validate Python syntax |
| `python scripts/build.py` | Build `dist/SheetSync.exe` via PyInstaller |
| `python scripts/build_installer.py` | Build the Inno Setup installer |

The desktop app loads `src/sheetsync/ui/dist/index.html`. Rebuild the UI before packaging or testing the production shell.

## Release Build

SheetSync uses Semantic Versioning. See [VERSION.md](../VERSION.md).

```powershell
npm run build
python -m compileall src scripts
python scripts\build.py
python scripts\build_installer.py
```

| Output | Purpose |
|---|---|
| `dist\SheetSync.exe` | Portable desktop executable |
| `packaging\installer\Output\SheetSyncSetup-<version>.exe` | Inno Setup installer |

Release checklist:
1. Update `packaging/installer/SheetSync.iss`.
2. Update `VERSION.md`.
3. Build the UI, EXE, and installer.
4. Tag the commit as `v<version>`.
5. Upload the setup EXE to GitHub Releases.

## Project Structure

```
src/
  sheetsync/
    api.py              PyWebView JS-to-Python bridge
    core/               auth, storage, sync engine, tray, watcher
    ui/                 React/Vite UI source
      dist/             built bundle loaded by PyWebView
  sheetsync_desktop.py  entry point
assets/
  icons/                app logo and Windows ICO
scripts/
  build.py              PyInstaller helper
  build_installer.py    Inno Setup helper
```

## Local Data

All runtime state is stored in `%APPDATA%\SheetSync`:

| File | Purpose |
|---|---|
| `config.json` | App settings and sync pair configuration |
| `credentials.json` | User-supplied Google OAuth Desktop client |
| `token.json` | Local Google OAuth token |
| `activity.json` | Sync activity history |
| `sync_queue.json` | Queued offline sync attempts |

These files are machine-local and should never be committed to source control.
