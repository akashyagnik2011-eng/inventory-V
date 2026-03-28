# VCL Stock — Inventory Dashboard

A React-based inventory dashboard for daily stock PDF uploads.  
**Parser calibrated to the new Mar-2026 PDF format.**

## 📁 File Structure

```
vcl-stock-inventory/
├── public/
│   └── index.html        ← PDF.js CDN loaded here
├── src/
│   ├── App.js            ← Main app + PDF parser
│   └── index.js          ← React entry point
├── package.json
├── vercel.json
└── .gitignore
```

## 🚀 Deploy to Vercel (GitHub method)

1. Create a new repo on GitHub (e.g. `vcl-stock-inventory`)
2. Upload all these files maintaining the folder structure
3. Go to [vercel.com](https://vercel.com) → New Project → Import from GitHub
4. Select the repo — Vercel auto-detects Create React App
5. Click **Deploy** — done!

## 📄 PDF Format (New — Mar-2026+)

Your daily stock PDF must have these columns in order:

| # | Column | Notes |
|---|--------|-------|
| 0 | Item Name | Carries forward for multi-lot rows |
| 1 | Supplier | Carries forward for multi-lot rows |
| 2 | Age | Days in stock |
| 3 | Lot No. | e.g. `1348/1` |
| 4 | U1 Drums | Dash `-` treated as 0 |
| 5 | U1 Qty | Dash `-` treated as 0 |
| 6 | U2 Drums | Dash `-` treated as 0 |
| 7 | U2 Qty | Dash `-` treated as 0 |
| 8 | Sum of Drums | Total drums |
| 9 | Sum of Qty | Total quantity |

## 🔧 Parser Changes (v2.0)

- **COL_X boundaries** re-calibrated to new PDF layout
- **Dash `-` handling** — dashes in drum/qty columns parsed as 0
- **U1 + U2 split columns** both extracted; Sum columns preferred
- **Lot regex** loosened to handle all real-world lot formats
- **Opening/Sample lots** with zero qty preserved

## 🛠 Local Development

```bash
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000)
