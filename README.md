# Overview

This is the code used to create the tutorial at <a href="https://www.kingcopeland.com/data-summaries-r/" target="_blank">https://www.kingcopeland.com/data-summaries-r/</a>.

## Develop in VS Code

With Docker running and the **Dev Containers** extension installed, open this
folder in VS Code and run **Dev Containers: Reopen in Container** from the
Command Palette. The container uses R 4.6.2 and Quarto. On creation, `renv`
restores the packages in `renv.lock`. The first restore can take several
minutes while R compiles packages.

The image includes the R language server for VS Code. If you created the
container before this was added, run **Dev Containers: Rebuild Container**
from the Command Palette to pick up the change.

- **Use Codex** by opening the Codex sidebar in the container window and
  signing in if prompted.
- **View HTML** by right-clicking `index.html` or another HTML file in
  Explorer and choosing **Show Preview** from Microsoft Live Preview.
  The checked-in tutorial is ready to view without rendering.
- **Rebuild the tutorial** by running `sh render.sh` in the container
  terminal after the restore finishes. This overwrites `index.html`.
