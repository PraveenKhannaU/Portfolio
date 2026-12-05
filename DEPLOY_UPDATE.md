# Update your existing GitHub / Vercel site

1. Extract this ZIP. Open the inner `portfolio_site` folder.
2. Replace the files in your existing GitHub repository, preserving the `src/` directory.
3. At minimum update `package.json`, `src/App.jsx`, `src/style.css` and `README.md`. The other files are included for a complete replacement.
4. Commit changes to the `main` branch. Your connected Vercel project should build automatically. Do not create another Vercel project.
5. If a deployment fails, open Vercel Build Logs. The new dependencies are `leaflet` and `react-leaflet`.

OpenStreetMap attribution is displayed on the live map. Locations are approximate. The website must have internet access to load map tiles.
