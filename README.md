# Resume Engineer

**A Claude Code skill for creating professional, achievement-driven resumes.**

Process and Skill Developed by Austin Johnnic.

---

## What This Skill Does

Most resume tools rewrite words. This skill **reframes how experience is communicated** — eliminating novice language patterns, surfacing hidden depth, quantifying achievements, and structuring content so hiring managers and ATS systems recognize the real scope of work.

## When to Use

- Create a resume from scratch
- Rewrite a resume for a specific job description
- Audit and strengthen an existing resume
- Optimize for ATS (Applicant Tracking Systems)
- Reframe experience for a career change
- Quantify achievements that feel unquantifiable
- Write a professional summary

## Key Features

- **8-stage methodology** — from context gathering through PDF generation
- **Novice pattern elimination** — a complete anti-pattern library for junior-sounding language
- **Professional reframing** — transforms task descriptions into systems thinking, architecture decisions, and scaled impact
- **Metrics extraction framework** — surfaces numbers from experience users think is unquantifiable
- **ATS optimization protocol** — keyword extraction, section formatting, and integration strategy
- **Career pivot support** — skill bridge mapping and resume format selection
- **PDF generation** — production-ready resumes via ReportLab with a clean, professional design system
- **Context mining** — extracts resume content from chat history and project documentation

## Installation

### Claude Code Skills
Drop the `resume-engineer/` folder into your Claude Code skills directory.

### Claude.ai
Upload as a `.zip` file to your Claude.ai skills.

```bash
zip -r resume-engineer.zip resume-engineer/
```

## Usage

Start a conversation and describe what you need:

```
"Build me a professional resume. Here's my background: [paste details]"
```

```
"Rewrite my resume for this job description: [paste JD]"
```

```
"Review my resume and make it stronger."
```

The skill will guide you through the appropriate workflow.

## Skill Structure

```
resume-engineer/
├── SKILL.md                              # Main skill file (router + methodology)
├── README.md                             # This file
└── references/
    ├── workflow-details.md               # Complete protocol for each workflow type
    ├── novice-patterns.md                # Anti-pattern library for junior language
    ├── reframing-patterns.md             # Transformation library (junior → senior)
    ├── metrics-extraction.md             # Framework for quantifying achievements
    ├── deep-dive-questions.md            # Question bank for extracting real experience
    ├── ats-optimization.md               # ATS compliance protocol
    ├── job-targeting.md                  # Job description alignment protocol
    ├── context-mining.md                 # Extracting content from chat history
    ├── career-pivot.md                   # Career change resume protocol
    ├── summary-patterns.md              # Professional summary templates
    └── pdf-generation.md                 # ReportLab template and design system
```

## License

MIT

## Credits

Developed by Austin Johnnic.
