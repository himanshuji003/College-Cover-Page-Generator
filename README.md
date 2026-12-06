<div align="center">

# 🎓 College Cover Page Generator

### Create professional practical-file cover pages in seconds.

A lightweight, browser-based cover page generator for college practical files. Customize student and subject details, preview the cover instantly, and download it as a **PDF** or an editable **Word document**.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![GitHub repo](https://img.shields.io/badge/GitHub-Repository-181717?logo=github)](https://github.com/himanshuji003/College-Cover-Page-Generator)

**[View Source Code](https://github.com/himanshuji003/College-Cover-Page-Generator)** · **[Report an Issue](https://github.com/himanshuji003/College-Cover-Page-Generator/issues)**

</div>

---

## 📖 Overview

**College Cover Page Generator** simplifies a repetitive part of preparing college practical files: formatting the front cover. Instead of manually arranging the institute name, department, subject, faculty details, and student information each time, you can fill in a few fields and generate a ready-to-use A4 cover page.

The current template is designed for the **Department of Information Technology, Dr. Akhilesh Das Gupta Institute of Professional Studies (ADGIPS), New Delhi**.

## ✨ Features

- 📝 **Live preview:** Changes appear on the cover page as you type.
- 📚 **Predefined subjects:** Select from included practical subjects, with their paper codes and faculty details automatically filled in.
- ⚙️ **Custom subject option:** Enter your own subject name, paper code, professor name, and designation.
- 👤 **Student details:** Add your name, enrollment number, and section.
- 📄 **PDF export:** Download a print-ready A4 PDF.
- 🗂️ **Word export:** Download an editable `.docx` file.
- 🏫 **College-branded layout:** Includes the institute heading, IT department name, logo, and submission details.
- 🚀 **Simple setup:** No backend, database, build step, or npm installation required.

## 🖼️ Preview

The page displays a live A4 cover preview beneath the form. It includes:

- Institute name and address
- Department name
- Practical file title, subject, and paper code
- College logo
- **Submitted to** and **Submitted by** sections

> **Tip:** Add a screenshot or animated demo to the repository in the future, then link it here to help visitors see the application before trying it.

## 🛠️ Tech Stack

| Technology | Purpose |
| --- | --- |
| HTML5 | Page structure and input form |
| CSS3 | Styling and A4 cover layout |
| Vanilla JavaScript | Subject selection, instant preview, and download logic |
| [docx.js](https://docx.js.org/) | Generates editable Word (`.docx`) files |
| [html2pdf.js](https://ekoopmans.github.io/html2pdf.js/) | Exports the displayed cover as a PDF |

The export libraries are loaded through CDNs; an internet connection may be needed for them to load.

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Edge, Firefox, etc.)
- Internet access to load the external document-generation libraries

### Run locally

**1. Clone the repository**

```bash
git clone https://github.com/himanshuji003/College-Cover-Page-Generator.git
```

**2. Move into the project folder**

```bash
cd College-Cover-Page-Generator
```

**3. Start a local web server**

If Python is installed, run:

```bash
python -m http.server 8000
```

**4. Open the app**

Visit **http://localhost:8000** in your browser.

> A local web server is recommended because the Word exporter fetches `logo.png` from the project directory. Opening `index.html` directly with `file://` may cause that fetch to fail in some browsers.

## 📋 How to Use

1. **Choose a subject** from the dropdown or select **Other (custom subject / professor)**.
2. **Enter subject and faculty details** if using the custom option.
3. **Fill in your name, enrollment number, and section**.
4. **Review the live preview** to make sure the details are correct.
5. Click **Download PDF** for a PDF copy or **Download Word** for an editable Word file.

Downloaded files are named using the selected subject and student name.

## 📁 Project Structure

```text
College-Cover-Page-Generator/
├── index.html       # UI, styles, subject presets, and export logic
├── logo.png         # College logo used in the cover page
└── README.md        # Project documentation
```

## ⚙️ Customization

### Add or update predefined subjects

Open `index.html` and find the `SUBJECTS` array. Each preset contains:

```javascript
{
  name: "Your Subject Name",
  code: "SUB-101P",
  prof: "Professor Name",
  desig: "(Assistant Professor)"
}
```

Add an entry or edit existing entries to match your subjects and faculty.

### Change the college branding

In `index.html`, update the institute heading, address, department name, and cover styling. Replace `logo.png` with the desired logo while keeping the same filename, or update the referenced image path in the code.

## 🔎 Notes & Limitations

- The current cover template is specifically designed for ADGIPS's IT department; it is **not yet** a multi-college template builder.
- Exports use fixed A4-style layout settings, so very long names or subject titles may need visual checking before printing.
- Download support depends on the browser and on the external JavaScript libraries loading successfully.
- The app runs entirely in the browser; the repository contains no backend or database.

## 🤝 Contributing

Suggestions, bug reports, and improvements are welcome. You can [open an issue](https://github.com/himanshuji003/College-Cover-Page-Generator/issues) or submit a pull request.

## 👨‍💻 Author

**Himanshu Kushwaha**  
GitHub: [@himanshuji003](https://github.com/himanshuji003)

If this project helps you, consider giving the repository a ⭐!
