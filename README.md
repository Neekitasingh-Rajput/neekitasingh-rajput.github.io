# Neekitasingh Rajput | Portfolio

Personal portfolio website of Neekitasingh Rajput, a B.Sc. Data Science and Mathematics student at CHRIST (Deemed to be University), Bengaluru.

**Live site:** https://neekitasingh-rajput.github.io/

## About

The site presents my research, projects, experience and credentials in one place. It covers:

- Quantum machine learning research and publications
- Software and data projects, including a Manufacturing Execution System built at Newen Systems
- Education, skills and relevant coursework
- Leadership, volunteering and achievements
- Certificates and a downloadable resume

## Sections

| Section | Content |
| --- | --- |
| Home | Introduction, resume download and profile links |
| About | Background, focus areas and key numbers |
| Education | Degree, school record and relevant coursework |
| Skills | Programming, web, data science, databases, BI, cloud and languages |
| Research | Conference papers and journal manuscript, with ORCID profile |
| Projects | Featured projects with code links where public |
| Experience | Professional experience, leadership and community work |
| Achievements | Awards and certificates |
| Contact | Email, location and professional profiles |

## Tech Stack

- HTML5, CSS3 and vanilla JavaScript, with no build step
- Font Awesome 6 for icons, Google Fonts (Source Serif 4, Source Sans 3 and JetBrains Mono) for typography
- Hosted on GitHub Pages

## Project Structure

```
neekitasingh-rajput.github.io/
|-- index.html
|-- style.css
|-- script.js
|-- resume.pdf
|-- Neekitasingh_Research_CV.pdf
|-- logo.jpg
|-- favicon.ico
|-- favicon-16x16.png
|-- favicon-32x32.png
|-- apple-touch-icon.png
|-- assets/
|   |-- og-image.png
|   `-- certificates/
|-- LICENSE
`-- README.md
```

## Run Locally

No installation is needed. Clone the repository and open `index.html` in a browser, or serve the folder with any static server:

```bash
git clone https://github.com/Neekitasingh-Rajput/neekitasingh-rajput.github.io.git
cd neekitasingh-rajput.github.io
python -m http.server 8000
```

Then visit http://localhost:8000.

## Updating Content

- **Resume and Research CV:** replace `resume.pdf` (general resume) or `Neekitasingh_Research_CV.pdf` (research CV). The download buttons keep the friendly filenames `Neekitasingh_Rajput_Resume.pdf` and `Neekitasingh_Rajput_Research_CV.pdf`.
- **Certificates:** add a full-size image and a 640 px wide thumbnail to `assets/certificates/`, then copy an existing `cert` block in `index.html`.
- **Placeholder links:** items marked "coming soon" use a `card-link is-disabled` element. Replace it with a normal `<a class="card-link">` once the link is ready. The Quantum ML card currently links to an email request for the code.

## Contact

- Email: rajputneekitasingh@gmail.com
- LinkedIn: https://www.linkedin.com/in/neekitasingh-rajput
- GitHub: https://github.com/Neekitasingh-Rajput
- ORCID: https://orcid.org/0009-0008-4499-3274

## License

Released under the MIT License. See the `LICENSE` file for details.
