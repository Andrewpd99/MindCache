# MindCache

MindCache is a local-first desktop notes app for quickly saving raw thoughts, code snippets, bugs, concepts, commands, study notes, and anything else worth remembering.

The first version is intentionally simple: open the app, dump a note, save it locally, and search it later.

## Current Status

MindCache is in early development.

The project currently uses Python 3.13 and uv for dependency and virtual-environment management.

The app can currently be started with:

```powershell
uv run mindcache
```

Notes, storage, search, and the desktop interface have not been implemented yet.

## User Guide

A Windows executable is not available yet.

## Developer Setup

Required global tools:

* Git
* Python 3.13 or newer
* uv

Clone the repository:

```powershell
git clone <repository-url>
cd MindCache
```

Set up the project environment:

```powershell
uv sync
```

Run MindCache:

```powershell
uv run mindcache
```

In VS Code, select the project interpreter:

```txt
.venv\Scripts\python.exe
```
