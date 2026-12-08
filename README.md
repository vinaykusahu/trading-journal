# TradePulse — Trading Journal & Analytics

Personal trading journal and analytics app. Created by **Vinay Sahu**.

## Put it on GitHub Pages
1. Upload these files to the **root** of your repository (no renaming, no editing):
   `index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`
2. Repository → Settings → Pages → Branch: `main`, folder `/ (root)` → Save.
3. Open `https://<your-username>.github.io/<repo-name>/`

You can also just double-click `index.html` on your computer — it works offline.

## Your data
- Every trade, note and screenshot is stored **only in your browser** (IndexedDB) on that device.
- GitHub only hosts the app code. **Never upload your backup .json file to a public repository.**
- Use *Backup & Restore* to move data to another device or browser.

## Built with
React 18 · TypeScript · Vite · Tailwind CSS · Apache ECharts · Dexie (IndexedDB) · Zustand · Zod · date-fns · decimal.js · PapaParse · ExcelJS · jsPDF.
The source code is in `tradepulse-source.zip` (`npm install`, `npm run dev`, `npm test`, `npm run build`).
