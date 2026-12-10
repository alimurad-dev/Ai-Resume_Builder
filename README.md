# 📝 ResumeCraft AI — Entry-Level Resume Builder

**Generates ATS-friendly resumes for entry-level jobs with Gemini AI, downloadable as PDF or Word.**

Enter your details, pick a target role, and get a resume written in a clean format that applicant-tracking systems can actually parse.

**🔗 [Live demo](https://ai-resumebuilder-ngz5pwdzozfuksrd9ppceb.streamlit.app/)** · `Python` `Streamlit` `Gemini API` `fpdf2` `python-docx`

---

## Why this exists

Students applying for their first job usually do not have a resume problem — they have a *wording* problem. Their experience is real, but it is described vaguely, and it never makes it past the first filter.

ResumeCraft AI takes the raw details and rewrites them as concrete, ATS-friendly bullet points, then hands back a document you can edit.

## Features

- **AI-written bullets** — Gemini turns short notes into achievement-style lines instead of responsibilities
- **ATS-conscious output** — plain structure, no columns or graphics that break parsing
- **PDF and Word export** — download as `.pdf` (via `fpdf2`) or `.docx` (via `python-docx`) so you can keep editing
- **Entry-level focus** — tuned for students and first-job applicants: projects, coursework and internships instead of long job histories
- **No sign-up** — runs as a Streamlit app with your own Gemini key

## Run it locally

```bash
git clone https://github.com/alimurad-dev/Ai-Resume_Builder.git
cd Ai-Resume_Builder
pip install -r requirements.txt
```

Set your Gemini API key — either as an environment variable:

```bash
# Windows
set GEMINI_API_KEY=your_api_key_here
# Linux / macOS
export GEMINI_API_KEY=your_api_key_here
```

…or in `.streamlit/secrets.toml`:

```toml
GEMINI_API_KEY = "your_api_key_here"
```

Then start the app:

```bash
streamlit run app.py
```

## How to use it

1. Fill in your details — education, projects, skills, any internships
2. Pick the role you are targeting
3. Click **Generate**
4. Review the output, tweak the wording to match your real experience
5. Download as PDF or Word

## Notes

- Always read what the model wrote before sending it. The AI drafts; you are still responsible for it being true.
- The app needs a Gemini API key — get one free at [Google AI Studio](https://aistudio.google.com/app/apikey).

## Project structure

```
Ai-Resume_Builder/
├── app.py             # Streamlit UI, Gemini call, PDF/Word export
├── requirements.txt
└── LICENSE
```

## License

MIT

---

Built by [Ali Murad](https://github.com/alimurad-dev) — Python & AI developer, Lahore, Pakistan.
