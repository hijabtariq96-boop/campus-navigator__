# Smart Campus Navigator — Emerson University Multan

A campus wayfinding and directory web project for **Emerson University Multan**, built in English with structured JSON campus data, local campus photography, Google Maps integration, and an optional C++ backend server.

## Project Structure

- `index.html` — Main web interface with hero section, campus overview, route and Google Maps panel, searchable and filterable location directory, facilities grid, and About section.
- `style.css` — Responsive stylesheet for desktop, tablet, and mobile layouts.
- `script.js` — Client-side logic for route selection, Google Maps embed and search links, search input, category filter buttons, and card selection.
- `campus_data.json` — Structured English dataset containing 19 campus locations and 8 student/academic facilities.
- `images/` — Local campus photographs referenced by `index.html`, `script.js`, and `campus_data.json`.
- `backend/navigator.cpp` — Optional C++ HTTP server (`httplib.h`) exposing `/` and `/api/locations` on port `8080`.

## Running on GitHub Pages

1. Extract the ZIP archive so `index.html`, `style.css`, `script.js`, `campus_data.json`, and `images/` are at the repository root (or inside your published folder).
2. Upload all files to your GitHub repository.
3. Enable **GitHub Pages** in the repository settings and open the published URL.

## Running with the C++ Server

1. Place `httplib.h` in your include path or project folder.
2. Compile `backend/navigator.cpp` with a C++17 compiler (and pthread linking on Linux/macOS):
   ```bash
   g++ -std=c++17 backend/navigator.cpp -o navigator -pthread
   ```
3. Run `./navigator` (or `navigator.exe` on Windows) from the project root so it can read `campus_data.json`.
