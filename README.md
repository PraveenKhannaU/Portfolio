# Praveen Khanna Udayakumar | Coastal Engineering Portfolio

A complete React + Vite portfolio containing **all 28 supplied project entries**, searchable cards, regional/discipline filters, a real interactive OpenStreetMap project-location explorer, contextual public links, and an HTML summary export.

## Deploy on Vercel
1. Extract this ZIP locally. Upload the **contents** of the `portfolio_site` folder to the root of your GitHub `Portfolio` repository (do not upload the ZIP as a single file).
2. In Vercel, select **Add New > Project**, connect GitHub and import `PraveenKhannaU/Portfolio`.
3. Framework preset: **Vite**. Build command: `npm run build`. Output directory: `dist`.
4. Deploy. Vercel generates a URL after the build succeeds.

## Local testing
With Node.js installed, run `npm install`, then `npm run dev` or `npm run build`.

## GitHub Pages alternative
In GitHub Actions, configure a static-site workflow that runs `npm ci` (after committing a lockfile) and `npm run build`, then deploys `dist`. Vite `base:'./'` supports a repository subpath.

## Content and permissions
- The 28 descriptions come from the CV supplied by Praveen. The 'Other CFD' entry is an aggregate.
- The map uses **Leaflet + OpenStreetMap** with real geographical tiles. Map tiles require an internet connection. Approximate markers are not surveyed site coordinates. Map data © OpenStreetMap contributors (ODbL), with attribution shown on the map.
- Curated reference URLs are inherited from the working draft and **have not all been independently checked**. Some provide only broader context and do not prove personal involvement.
- No third-party images, maps, or logos are included. Linked third-party content remains copyrighted by its owners.
- Review confidentiality with the recruitment representative before making the repository or deployed website public. Vercel preview URLs are not necessarily access-controlled.
