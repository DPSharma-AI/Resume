# Suggested MCP Projects to Build

These are ideas for you to build. They are not your work yet, so add one to the resume only after you've built it and pushed it to GitHub. Each one plays to your strengths as a data science professor and gives you a resume bullet with a measurable result.

The strong AI engineer resumes I reviewed have a few things in common. They show two or three shipped projects with GitHub links, a clear tech stack for each, and a result in every bullet (users, speed, accuracy). They are also specific about tools, for example "MCP server with 5 tools" rather than "worked with agents."

---

## 1. Dataset Explorer MCP Server *(start here: easiest, most on-brand)*
Lets Claude load a CSV or database table and run summaries, filters, group-bys, correlations and charts on request.
- **Stack:** Python, MCP Python SDK, pandas, matplotlib
- **Skills shown:** tool design, safe data access, returning results that fit in context
- **Resume bullet once built:** "Built an MCP server with [N] tools that lets AI assistants explore tabular data in plain language; used by [N] students in [course]."

## 2. Course Teaching Assistant MCP Server
Connects your lecture notes, slides and syllabus to Claude using RAG, so students can ask questions and get answers that cite the right lecture.
- **Stack:** Python, MCP SDK, embeddings, a vector database (Chroma or pgvector)
- **Skills shown:** RAG, MCP resources, measuring answer accuracy
- **Resume bullet once built:** "Deployed a RAG-based MCP teaching assistant over [N] lectures, answering [N] student questions with [X]% rated helpful."

## 3. Research Paper Assistant MCP Server
Wraps the arXiv and Semantic Scholar APIs so Claude can search papers, pull abstracts and citations, and draft literature summaries.
- **Stack:** Python or TypeScript, MCP SDK, public REST APIs
- **Skills shown:** API integration, rate limiting, prompts as MCP prompt templates
- **Resume bullet once built:** "Built an MCP server integrating [N] scholarly APIs to automate literature review, cutting search time from [X] hours to [Y] minutes."

## 4. AutoML Experiment Runner MCP Server
Lets Claude train and compare scikit-learn models on a dataset, report metrics and explain the results.
- **Stack:** Python, MCP SDK, scikit-learn, MLflow (optional)
- **Skills shown:** long-running tools, structured outputs, ML evaluation
- **Resume bullet once built:** "Created an MCP tool for training and comparing [N] model types with automatic metric reports."

## 5. Grading and Feedback Helper MCP Server *(more advanced)*
Reads student code submissions, runs tests in a sandbox and drafts feedback against a rubric for you to review.
- **Stack:** Python, MCP SDK, a sandboxed code runner, rubric files
- **Skills shown:** safe code execution, human-in-the-loop review, privacy handling
- **Resume bullet once built:** "Built an MCP grading assistant that drafted feedback for [N] submissions, cutting grading time by [X]%."

---

**Tip:** You seem to have MCP servers already set up on your Mac (an expense tracker, weather and Manim). If you built any of those yourself, they can go on the resume now. Tell me what they do and I'll write them up.

### Resumes and guides reviewed
- [Showcase Agentic AI Development on Your Resume (Underdog.io)](https://underdog.io/blog/agentic-ai-development-on-your-resume)
- [AI Engineer Resume Guide 2026 (Careery)](https://careery.pro/blog/ai-careers/ai-engineer-resume-guide)
- [AI Engineer Resume Examples (BeamJobs)](https://beamjobs.com/resumes/ai-engineer-resume-examples)
- [LLM Engineer Resume Examples (Teal)](https://tealhq.com/resume-examples/llm-engineer)
- [AI Engineer Resume Guide (ResumeGeni)](https://resumegeni.com/blog/ai-engineer-resume-examples)
