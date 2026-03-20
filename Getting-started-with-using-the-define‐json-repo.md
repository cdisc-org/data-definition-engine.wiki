## Getting Started with the Makefile (Windows)

1. **Clone the repo**
```bash
git clone https://github.com/TeMeta/define-json
cd define-json
```

2. **Install `make`** — reads and runs the Makefile commands
- Open PowerShell as Administrator
- Check if already installed: `make --version`
- If not, install via Chocolatey: `choco install make`
- If you don't have Chocolatey yet, check first: `choco --version`
- If missing, install Chocolatey from https://chocolatey.org/install

3. **Install `poetry`** — manages Python dependencies used by the Makefile
- Install via pipx: `pipx install poetry`
- If pipx is missing, run: `pip install pipx` then `pipx ensurepath`, then restart PowerShell

4. **Install all project dependencies**
```bash
make install
```

5. **Explore available commands**
```bash
make help
```

## Footnote
- If you need to uninstall dependencies for any reason, run `poetry env remove --all`