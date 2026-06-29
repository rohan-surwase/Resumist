# Resumist

**A fully client-side resume builder — no backend, no sign-up, no data ever leaves your browser.**

Build a professional, print-ready PDF resume in minutes. Choose from 10 templates, toggle sections on/off, and download a high-quality A4 PDF with one click.

---

## ✨ Features

- **10 Resume Templates** — Classic Navy, Saffron India, Emerald, Minimal, Slate, Royal Indigo, Compact Executive, Academic, Creative, One-Page Fresher
- **Live Preview** — Resume updates in real time as you type
- **High-Quality PDF Export** — 4× supersampled PNG rendering via `html2canvas` + `jsPDF` (sharp text at any zoom)
- **Overflow Detection** — Warns when content exceeds one A4 page; auto-generates multi-page PDFs
- **Toggleable Sections** — Declaration, Achievements, Projects, Certifications, Languages, Photo Placeholder, Notice Period, Soft Skills
- **4 UI Themes** — Default, Midnight, Ocean, Forest
- **Completion Progress Bar** — Tracks how filled-in your resume is
- **Zero Dependencies to Install** — Single HTML file, works offline after first load

---

## 🚀 Getting Started

No build step. No npm install. Just open the file.

```bash
git clone https://github.com/your-username/resumist.git
cd resumist
open resume-generator.html   # or double-click it
```

Or use it directly from GitHub Pages if you have it enabled.

---

## 🗂 Templates

| Template | Best For |
|---|---|
| Classic Navy | MNCs, IT companies, corporate roles |
| Saffron India | Startups, product & marketing roles |
| Emerald | Finance, consulting & banking |
| Minimal | ATS-optimised, passes all scanners |
| Slate | TCS, Infosys, Wipro & large IT firms |
| Royal Indigo | Design, creative & tech leadership |
| Compact Executive | Senior professionals, extensive experience |
| Academic | PhD, professors & researchers |
| Creative | Designers, marketers & startup founders |
| One-Page Fresher | Campus placements, first job, 0–2 yrs exp |

---

## 📋 Sections

Fill in your details across these form sections:

- **Personal Info** — Name, title, email, phone, city, LinkedIn, GitHub, notice period
- **Profile Summary**
- **Work Experience** — Multiple entries with employment type and bullet descriptions
- **Education** — Degree, specialisation, institution, year, grade
- **Skills** — Comma-separated, rendered as tags
- **Projects** — Title, tech stack, year, description
- **Certifications** — With issuing organisation and year
- **Languages**
- **Achievements**
- **Declaration**

Each section except the core ones can be toggled off from the **Features** panel.

---

## 📄 PDF Export

The PDF engine uses a direct `html2canvas` → `jsPDF` pipeline (no `html2pdf.js` wrapper):

- Captures the resume at **4× resolution** for crisp, print-quality output
- Exports as **lossless PNG** — no JPEG compression blur
- Slices multi-page content into exact A4 pages with no phantom blank pages
- Output size: A4 (210 × 297 mm), portrait

---

## 🛠 Tech Stack

| Library | Version | Purpose |
|---|---|---|
| [html2canvas](https://html2canvas.hertzen.com/) | 1.4.1 | DOM → canvas rendering |
| [jsPDF](https://github.com/parallax/jsPDF) | 2.5.1 | Canvas → PDF generation |
| Google Fonts | — | Playfair Display, Inter, Space Grotesk, Cormorant Garamond, Poppins, DM Sans |

No frameworks. No bundler. Vanilla HTML, CSS, and JavaScript.

---

## 📁 Project Structure

```
resumist/
└── resume-generator.html   # Entire app — styles, markup, and JS in one file
└── README.md
```

---

## 🤝 Contributing

Pull requests are welcome. For major changes, open an issue first to discuss what you'd like to change.

1. Fork the repo
2. Create your branch (`git checkout -b feature/my-feature`)
3. Commit your changes (`git commit -m 'Add my feature'`)
4. Push to the branch (`git push origin feature/my-feature`)
5. Open a Pull Request

---

## 📝 License

[MIT](LICENSE)
