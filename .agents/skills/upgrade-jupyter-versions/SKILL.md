---
name: upgrade-jupyter-versions
description: >-
  Use this skill when the user asks to upgrade or update the jupyterfails
  monorepo to newer stable JupyterLab, Notebook, JupyterLite, or kernel
  versions (e.g. "upgrade jupyterlab/jupyterlite", "update to latest jupyter
  versions"). Covers version research, config/dependency updates, lockfile
  deduplication, and full build/lint/test/JupyterLite verification.
---

# Upgrade JupyterLab & JupyterLite Versions

Follow this runbook to upgrade `/workspaces/jupyterfails` to newer stable JupyterLab, Jupyter Notebook, JupyterLite, and kernel releases.

## 1. Research Target Versions & Breaking Changes

1. Inspect the current pinned versions in `Dockerfile.development`, `package.json`, `packages/*/package.json`, `packages/*/pyproject.toml`, and `.github/workflows/build.yml`.
2. Check the latest stable releases (PyPI, conda-forge, GitHub Releases, npm) for:
   - `jupyterlab` and `@jupyterlab/*`
   - `notebook` and `@jupyter-notebook/application`
   - `jupyterlite-core` and `@jupyterlite/*`
   - `jupyterlite-pyodide-kernel`
   - `jupyterlite-xeus`
   - `jupyter-builder` and `@jupyter/builder`
   - `@lumino/widgets` (check the version range required by the target `@jupyterlab/application`)
3. Review release notes and extension migration guides between the current and target versions for:
   - Minimum Python version (`requires-python`) and Node.js version changes.
   - Renamed or newly added default JupyterLab / JupyterLite plugins (which affect `examples/jupyterlite/jupyter-lite.json` `disabledExtensions`).
   - API changes affecting `packages/*/src/` (e.g., `ILicensesClient`, `Contents.IDrive`, `SettingManager`, `SidePanel`, `InspectorPanel`, HTML sanitizer, Jest ESM config).
4. **Confirm key decisions with the user** before editing if there are trade-offs (e.g., pre-release kernel versions, disabling new default UI plugins, or major `jupyterlite-xeus` jumps).

## 2. Update Environment, CI, and Python Packaging

1. **`Dockerfile.development`**:
   - Update conda pins for `jupyterlab`, `notebook`, `nodejs` (if needed), `jupyterlite-core`, `jupyterlite-pyodide-kernel`, and `jupyterlite-xeus`.
2. **`.github/workflows/build.yml`**:
   - Update `python-version` in `test_isolated` to at least the new minimum Python version.
   - Update `jupyterlab>=X.Y.0,<5` bounds consistently across `build`, `test_isolated`, and `integration-tests`.
3. **All 6 `pyproject.toml` files** (root `pyproject.toml` and `packages/{applet-view,filesystem-extension,interceptor,launcher,jupyterreactedit}/pyproject.toml`):
   - Update `jupyter-builder>=X.Y.0` in `[build-system].requires` (keep all packages consistent; do not leave `jupyterlab>=...` in `[build-system]`).
   - Update `requires-python` and `Programming Language :: Python :: 3.x` classifiers (all Python packages except `jupyterreactedit` which has no Python classifiers).
   - Update `[tool.jupyter-releaser.hooks].before-build-npm` to install `'jupyterlab>=X.Y.0,<5'`.

## 3. Update npm Dependencies Across the Monorepo

Watch out for **JupyterLab npm subpackage version skew** — verify exact matching versions for the target JupyterLab release:
- `@jupyterlab/apputils` is typically one minor ahead of `@jupyterlab/application`.
- `@jupyterlab/observables` (`5.x`), `@jupyterlab/coreutils` (`6.x`), `@jupyterlab/services` (`7.x`), `@jupyter-notebook/application` (`7.x`), `@jupyter/ydoc` (`4.x`).
- `@lumino/widgets` must match the range required by the target `@jupyterlab/*` packages to avoid duplicate `@lumino/widgets` copies in `node_modules`.

Update these files:
- `package.json` (root): `@jupyter/builder`, `@jupyterlab/testutils`.
- `packages/applet-view/package.json`
- `packages/filesystem-extension/package.json`
- `packages/interceptor/package.json`
- `packages/launcher/package.json`

**Check `sharedPackages` drift:** Lerna does not bump `jupyterlab.sharedPackages[*].requiredVersion` on release. Verify `requiredVersion` in `applet-view`, `interceptor`, and `launcher` matches the current monorepo version in `package.json`.

## 4. Update JupyterLite Example Configuration

1. **`examples/jupyterlite/jupyter-lite.json`**:
   - Update `disabledExtensions` for any renamed plugin IDs or new default plugins that should stay hidden in the minimal embedded UI.
2. **`examples/jupyterlite/environment.yml`**:
   - Do **not** guess `emscripten-forge` channel changes. After updating `jupyterlite-xeus` in conda, check its default channel in `jupyterlite_xeus/constants.py` (`DEFAULT_CHANNELS`) and only change `environment.yml` if required and verified by a build.

## 5. Update Local Conda Env, Deduplicate Lockfile & Build

Activate the conda environment and update it to match `Dockerfile.development`:

```bash
source ~/miniconda3/etc/profile.d/conda.sh
conda install -y -n failscomponents --override-channels --strict-channel-priority \
  -c conda-forge -c nodefaults \
  jupyterlab=<VER> notebook=<VER> jupyterlite-core=<VER> \
  jupyterlite-pyodide-kernel=<VER> jupyterlite-xeus=<VER> "jupyter-builder>=<VER>"
conda activate failscomponents
```

Regenerate and deduplicate `yarn.lock`, then run a production build:

```bash
jlpm install && jlpm dedupe && jlpm build:prod
```

- Always run `jlpm dedupe` after updating versions. Without it, transitive deps like `@jupyter-widgets/jupyterlab-manager` can stay pinned to older `@jupyterlab/*` or `@lumino/widgets` versions in `yarn.lock`, causing TypeScript `Types have separate declarations of a private property` errors.
- Fix any TypeScript API breaking changes in `packages/*/src/` until all 5 packages succeed.

## 6. Verification Checklist

Run every check below inside the activated `failscomponents` conda environment:

1. **Clean-tree lint, unit tests, and rebuild** (matches CI order; Prettier fails if run on generated `lib/` / `labextension/` files):
   ```bash
   jlpm clean:all && jlpm run lint:check && jlpm run test && jlpm build:prod
   ```
   If formatting issues appear in source files, fix with `jlpm run lint` and re-run `lint:check`.

2. **Editable install & labextension registration** (all 4 Python extension packages):
   ```bash
   for pkg in applet-view filesystem-extension interceptor launcher; do
     (cd "packages/$pkg" && pip install -e . && jupyter-builder develop --overwrite .) || exit 1
   done
   jupyter labextension list
   ```
   Confirm all four `@fails-components/*` extensions show `enabled OK` under the new JupyterLab version.

3. **JupyterLab server startup check**:
   ```bash
   python -m jupyterlab.browser_check --no-browser-test --allow-root
   ```

4. **JupyterLite example build** (always delete `jupyterLiteFailsOut` and `.jupyterlite.doit.db` first — otherwise `doit` may skip unpacking the new `jupyterlite-app` tarball while overwriting `extensions/`, causing browser runtime version mismatches):
   ```bash
   (cd examples/jupyterlite && rm -rf jupyterLiteFailsOut .jupyterlite.doit.db && \
     jupyter lite build --XeusAddon.environment_file=environment.yml)
   ```
   Verify the build exits 0, `jupyterLiteFailsOut/jupyter-lite.json` reports the new `"appVersion"`, and it bundles all 4 `@fails-components/*` federated extensions and the `xeus-python` environment.

5. **Final review**:
   Run `git status -s` and `git diff --stat` to confirm only intended files were modified and no temporary build artifacts remain.
