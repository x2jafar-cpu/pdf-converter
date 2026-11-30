# PDF → Word / Excel Converter & Online Editor

Ek single-file web app: **har tarah ki PDF** upload karein, browser mein hi edit karein, phir `.docx` ya `.xlsx` download karein.
Koi server nahi, koi upload nahi. Sab kuch user ke browser mein chalta hai, isliye GitHub Pages pe free host ho jata hai.

## Kaun si PDF chalti hai
| PDF type | Kya hota hai |
|---|---|
| Normal text PDF | Seedha text nikalta hai (headings, paragraphs) |
| Scanned / photo PDF | **OCR** (Tesseract.js) se padhta hai, Hindi, Marathi, English aur 12+ bhashayein |
| Mixed PDF | Jis page pe text nahi, sirf us page pe OCR (Auto mode) |
| Garbled text (purane Hindi fonts) | "Hamesha OCR" chunein |
| Password-protected | Password poochta hai |
| Rotated / landscape pages | Sahi seedha padhta hai |
| Table wali PDF | Word mein asli table, Excel mein rows/columns |
| Photo, logo, stamp, signature | "Page ki image daalo" se us page ki tasveer Word mein daal sakte hain |

## Exact layout mode (default ON)
Har text-box PDF ki asli jagah par rakha jata hai (koi reflow nahi, columns nahi hilte). Table ki lines, boxes, rang aur background original page ki image ke roop mein peeche lagte hain. Word mein text phir bhi edit ho sakta hai. Excel mein rows/columns original ke hisaab se bante hain.

## Features
- Drag & drop upload, progress aur Cancel button
- **Word mode**: bold / italic / underline, H1 / H2, lists, alignment, undo / redo, find & replace, tables edit
- **Excel mode**: cell edit, row / column add ya delete, har page ki alag sheet ya sab ek sheet mein, "Column gap" slider
- "Original PDF page dekhein" panel: OCR ya table ko asli page se compare karne ke liye
- Download: `.docx` (docx library) aur `.xlsx` (SheetJS)

## GitHub pe chalane ke steps
1. GitHub pe naya repository banayein (e.g. `pdf-converter`).
2. `index.html` aur `README.md` upload karein (Add file → Upload files).
3. **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder = `/ (root)` → Save.
4. 1-2 minute baad site live: `https://<aapka-username>.github.io/pdf-converter/`

Local test: `index.html` ko seedha browser mein khol lein (internet chahiye, kyunki libraries CDN se load hoti hain).

## Dhyan rakhein
- OCR pehli baar bhasha ka data download karta hai (kuch MB), isliye thoda time lagta hai. Badi scanned PDF mein har page ~5-20 second le sakta hai.
- OCR 100% sahi nahi hota. Spelling aur numbers ek baar check karein (preview panel isi liye hai).
- Layout approximate hota hai. Complex tables, multi-column newspaper layout aur images perfectly copy nahi hote. Isi liye online edit ka option hai.
- Libraries CDN se aati hain (pdf.js, Tesseract.js, docx, SheetJS). Offline use ke liye inhe repo mein download karke script paths badal dein.

## Libraries
[pdf.js](https://mozilla.github.io/pdf.js/) · [Tesseract.js](https://tesseract.projectnaptha.com/) · [docx](https://docx.js.org/) · [SheetJS](https://sheetjs.com/)
