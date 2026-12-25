# AGENTS.md

This repository (`@fails-components/jupyter-monorepo`) is a Lerna/Yarn monorepo containing four JupyterLab / JupyterLite extensions (`applet-view`, `filesystem-extension`, `interceptor`, `launcher`), a React wrapper (`jupyterreactedit`), and a JupyterLite deployment example (`examples/jupyterlite`).

## Environment

- Activate the conda environment before running Python, `jlpm`, `jupyter-builder`, or `jupyter lite` commands:
  ```bash
  source ~/miniconda3/etc/profile.d/conda.sh && conda activate failscomponents
  ```
- Run `jlpm clean:all` before `jlpm run lint:check` (Prettier checks all matching files, including generated `lib/` and `labextension/` outputs if present).

## Workspace Skills

- **Upgrade JupyterLab / JupyterLite versions:** Follow [.agents/skills/upgrade-jupyter-versions/SKILL.md](.agents/skills/upgrade-jupyter-versions/SKILL.md) whenever updating the monorepo to new stable JupyterLab, Notebook, JupyterLite, or kernel releases.
