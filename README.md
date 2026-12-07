# Light / Dark Mode Toggle

A small, dependency-free web demo that switches the page background between light and dark when the checkbox toggle is changed.

## Features

- A checkbox-based toggle styled as a switch
- White background when unchecked and black background when checked
- Plain HTML, CSS, and vanilla JavaScript; no build tools or packages

## Run locally

Clone the repository and serve it with any static file server. Opening `index.html` directly in a modern browser also works.

### Windows (PowerShell)

```powershell
git clone https://github.com/chaitanya-kondemsetti/light-dark.git
cd light-dark
py -m http.server 8000
```

Visit <http://localhost:8000>. If `py` is not available, install Python 3 and use `python -m http.server 8000`.

### macOS (Terminal)

```bash
git clone https://github.com/chaitanya-kondemsetti/light-dark.git
cd light-dark
python3 -m http.server 8000
```

Visit <http://localhost:8000>. Stop the server with `Ctrl+C`.

## Project files

```text
light-dark/
├── index.html      # Toggle markup and page entry point
├── Dark-Mode.css   # Switch styling
├── Dark-Mode.js    # Background color toggle behavior
└── LICENSE         # MIT License
```

## How it works

`Dark-Mode.js` listens for changes to the checkbox in `index.html`. When selected, it sets the page background to black; when cleared, it restores the white background. The visual switch is styled in `Dark-Mode.css`.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE) for details.
