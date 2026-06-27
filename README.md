# resume-cover-letter-builder

Python script that generates tailored resumes and cover letters for specific job postings using AI — outputs ready-to-send PDFs.

## What This Does

Takes a job description + your base resume → outputs a customized resume and cover letter PDF, tailored to the role's keywords and requirements.

**Workflow:**
1. Paste a job description URL or text
2. Script extracts key requirements and keywords
3. AI rewrites resume bullets to match the role
4. Generates a matching cover letter
5. Outputs polished PDFs ready to submit

## Tech Stack

- Python 3.11
- Ollama (local AI — Llama3.2 / Mistral)
- ReportLab (PDF generation)
- BeautifulSoup (job posting scraper)
- python-docx (resume parsing)

## Features

- ATS-optimized formatting
- Keyword density matching
- Bilingual support (English / Spanish)
- Multiple resume templates (modern, classic, minimal)
- Batch mode: tailor resume for 10+ jobs at once

## Usage

```bash
pip install -r requirements.txt
python build_resume.py --job-url "https://..." --output ./output/
```

Output: `resume_CompanyName_RoleName.pdf` + `cover_letter_CompanyName.pdf`

## Connect

Built by Jorge Ortiz · [jorgeortiz3333@gmail.com](mailto:jorgeortiz3333@gmail.com) · Open to remote roles in marketing, e-commerce, and automation.
