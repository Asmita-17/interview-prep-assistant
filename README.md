# InterviewFit: interview prep from any job description

**Try it:** https://asmita-17.github.io/interview-prep-assistant/

Job seekers often prepare with generic question lists, so they practise answers that don't match what a specific team cares about. InterviewFit reads a job description and gives you:

- **What the team is hiring for:** the 4 to 6 skills the job description stresses, each with a quote as evidence
- **8 tailored interview questions,** each with why they'd ask it and what a strong answer covers
- **Gaps to prepare for,** if you add a few lines about your background
- **Practice feedback:** type an answer and get scores for structure, specificity and relevance, plus a stronger opening line
- **Type or speak your answers:** choose Typing or Speaking for each question (your default is remembered). Speaking turns your voice into text you can edit, then shows your speaking time, pace and filler-word count
- **A quality check (evals)** on every result, scored in the browser without AI
- **An eval log:** every live run is saved in your browser with its scores, your Useful / Not useful ratings, time and token counts, with a prompt v1 vs v2 comparison and CSV export

## Two modes

| Mode | What it does |
|---|---|
| Sample mode | Loads a made-up job description with results generated in advance, so anyone can try the app without a key |
| Live AI mode | Paste a free Gemini API key from Google AI Studio to analyse any job description. The app lists the Flash models your key can use and picks the newest stable one |

The key stays in your browser tab and is sent only to Google's Gemini API. There is no server.

## How quality is checked

| Check | What it measures | Target |
|---|---|---|
| Specific to this job | Questions that use at least 2 key words from the job description | 60%+ |
| Skills covered | Skills from the job description with at least one question | 80%+ |
| Question types | Different kinds of question (behavioral, analytical, product sense, technical, AI) | 4+ |
| Repeated questions | Pairs of questions that are too similar | 0 |

The model is asked for structured JSON, and every question must name something specific from the job description. Results that miss a target are marked pink for review. You can also rate each question Useful or Not useful; the eval log compares two prompt versions on all of these, plus speed and tokens.

## Built with

One HTML file: plain JavaScript and the Gemini API (`generateContent` with JSON output). No framework, no backend.

---
Asmita Parmar · Not affiliated with Google
