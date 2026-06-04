# Installation

You need Rhino 8 (with the Grasshopper Python 3 / `RhinoCode` script component).
There are two ways to run a component: from a **local copy** of the repository,
or **straight from GitHub**.

## Option A — local loader

1. Paste [`loaders/gh_dynamic_loader.py`](https://github.com/Anton1oK/EarthworkGH/blob/main/loaders/gh_dynamic_loader.py)
   into one Grasshopper Python 3 component.
2. Connect a Grasshopper **File Path** parameter to its first input.
3. Point the File Path to one of the scripts in `gh_components/`. The loader
   auto-detects the project folder from that path, so the kit is portable — copy
   the folder anywhere and the components resolve their own location.
4. Recompute. The first pass sets the input/output sockets; the second runs the
   component.

Use one loader component per script (each with its own File Path).

## Option B — remote loader (from GitHub)

Run a component directly from this repository — useful for sharing without
sending files around.

1. Paste [`loaders/gh_remote_loader.py`](https://github.com/Anton1oK/EarthworkGH/blob/main/loaders/gh_remote_loader.py)
   into one Grasshopper Python 3 component. It already defaults to
   `GITHUB_REPO = "Anton1oK/EarthworkGH"` and `GITHUB_REF = "main"`. For a
   reproducible pin, set `GITHUB_REF` to a release tag such as `v0.8.0`.
2. Connect a text panel with the component name (e.g.
   `gh_01_cut_fill_cartogram`) to the **first** input.
3. Recompute. The first pass downloads the modules + component (cached under the
   OS temp folder, per repo and ref) and sets the sockets; the second runs it.
   The `repo` / `ref` / `refresh` sockets let you override per instance; toggle
   `refresh` to pull the latest code.

The remote loader fetches `manifest.json` and mirrors every listed module and
component into the cache, so any component name resolves offline after the first
sync. Requires internet access from Rhino and a public repo.

## Setting up sockets and type hints

On some Rhino builds the script component does not auto-assign type hints. If a
**Curve** or **Mesh** input arrives as a `Guid` and the component complains, set
the input's type hint manually on the loader component (right-click the input →
*Type hint* → Curve / Mesh). All inputs are single-value (**item** access).

## Verifying the model units

Drop [`gh_00_units`](Component-Reference#gh_00_units--verify-the-model-units) on
the canvas first. It reports the detected unit and the conversion the tools use,
and warns if the document is unitless. The kit works in millimetres, centimetres,
metres, inches or feet — but a unitless document would otherwise be assumed to be
metres.

## Running the tests (developers)

```
python -m pytest
```

The pure-Python suite runs offline (no Rhino) on Python 3.9 / 3.11 / 3.12, the
same matrix CI uses. The Rhino smoke test (`tests/rhino_smoke_test.py`) must run
inside Rhino and is excluded from the offline run.
