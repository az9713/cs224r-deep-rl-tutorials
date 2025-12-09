# Claude Code Instructions for CS224R Tutorial Generation

This document contains the exact prompts and instructions used with Claude Code to generate the CS224R tutorial series.

---

## Overview

**Objective**: Generate 18 comprehensive HTML tutorials for Stanford CS224R (Deep Reinforcement Learning, Spring 2025) using lecture slides and YouTube transcripts as source material.

**AI System**: Claude Code with Opus 4.5 (claude-opus-4-5-20251101)

**Generation Date**: December 9, 2025

---

## Source Materials Location

```
cs224r_lecture_notes_comet/
├── slides/           # 18 PDF lecture slides
└── transcripts/      # 18 TXT YouTube transcripts
```

---

## Prompt 1: Initial Instructions

This is the complete initial prompt given to Claude Code:

```
In the current working directory, you will find

* 18 pdf files in the slides directory, and
* 18 txt files in the transcripts directory.

The PDFs are lecture slides for Stanford CS224R in Spring 2025.

The txt files are the corresponding transcripts of the YouTube lecture videos.

The name of each file starts with a number.

For example, 9.txt and 09_cs224r-2025-rlhf.pdf form a pair.

You need to:

(1) Pair up the text file and the PDF file with the same numerical prefix
(e.g. You will pair 9.txt with 09_cs224r-2025-rlhf.pdf).

(2) Use pdf2txt to read the pdf file.

(3) Create a tutorial

* Use the content of the txt and the pdf file and your vast knowledge,
  create a detailed tutorial for each lecture.
* Fill in any gaps for the topic discussed in the lecture.
* Do not shy away from Math.
* Express clearly each Math symbol.
* Give intuitions for each Math expressions, especially the complicated looking RL objective functions.
* Include homework questions and answers.
* Include key takeaways that the student must memorize for exams.
* Include likely interview problems and answers for interview practice.

(4) Output the tutorial to a nicely formatted HTML file.

* All Math expressions must be rendered as "compiled" Latex expressions.

At any time if you have any doubts, please ask me questions before you proceed to the next step.
```

---

## Prompt 2: Continuation After First Tutorial

After Claude Code generates the first tutorial (Lecture 1), use this prompt to continue:

```
Very nice. Please proceed with the remaining 17 lectures with the same theoretical and mathematical rigor as Lecture 1.
```

---

## Prompt 3: Session Resume (Context Overflow)

When Claude Code hits context limits and a new session begins, use this prompt:

```
Please continue the conversation from where we left it off without asking the user any further questions. Continue with the last task that you were asked to work on.
```

---

## Expected Claude Code Workflow

### Per Tutorial Generation

1. **File Discovery**
   - Claude uses `Glob` tool to find PDF: `slides/{NN}*.pdf`
   - Claude uses `Read` tool to load transcript: `transcripts/{N}.txt`

2. **Content Extraction**
   - Claude uses `Bash` tool to run pdfminer.six:
   ```python
   python -c "
   import sys
   sys.stdout.reconfigure(encoding='utf-8')
   from pdfminer.high_level import extract_text
   text = extract_text(r'slides/{filename}.pdf')
   print(text)
   "
   ```

3. **Tutorial Generation**
   - Claude synthesizes PDF content, transcript content, and domain knowledge
   - Generates HTML with inline CSS and MathJax

4. **File Output**
   - Claude uses `Write` tool to create `tutorials/lecture_{NN}_{topic}.html`

### Parallel Operations

Claude Code executes independent operations in parallel for efficiency:
- Reading transcript and finding PDF happen simultaneously
- PDF extraction follows after filename is known

---

## Output Specifications

### Required Tutorial Components

Each tutorial MUST include:

1. **Header** with title and course information
2. **Navigation links** to previous/next lectures
3. **Table of Contents** with anchor links
4. **Content sections** with:
   - Definition boxes (purple gradient)
   - Intuition boxes (pink gradient)
   - Algorithm boxes (blue gradient)
   - Example boxes (light teal/pink)
   - Warning boxes (orange/red gradient)
5. **Homework Problems** (3-4 minimum) with detailed solutions
6. **Interview Questions** (4-6 minimum) with model answers
7. **Key Takeaways** for exam memorization
8. **Footer navigation** (repeat of header nav)

### MathJax Requirements

- Use MathJax 3.x CDN
- Inline math: `\( ... \)`
- Display math: `\[ ... \]`
- All RL notation must be properly typeset

### HTML Requirements

- HTML5 doctype
- UTF-8 encoding
- Inline CSS (no external stylesheets)
- Self-contained (works offline except MathJax)

---

## Troubleshooting

### If PDF Extraction Fails

Ensure the Python command includes UTF-8 reconfiguration:
```python
sys.stdout.reconfigure(encoding='utf-8')
```

### If Claude Stops Mid-Tutorial

Use the session resume prompt (Prompt 3 above).

### If Output Quality Drops

Explicitly remind Claude:
```
Please maintain the same theoretical and mathematical rigor as the earlier tutorials. Include detailed derivations, intuitions, homework problems, and interview questions.
```

---

## Verification Checklist

After all tutorials are generated, verify:

- [ ] All 18 HTML files exist in `tutorials/`
- [ ] Each file opens correctly in browser
- [ ] MathJax renders all equations
- [ ] Navigation links work between lectures
- [ ] No placeholder text remains
- [ ] Each tutorial has homework and interview sections

---

## File Pairing Reference

| Transcript | PDF Slide |
|------------|-----------|
| 1.txt | 01_cs224r_intro_2025.pdf |
| 2.txt | 02_cs224r_imitation_2025.pdf |
| 3.txt | 03_cs224r_policy_gradients_2025.pdf |
| 4.txt | 04_cs224r_actor_critic_2025.pdf |
| 5.txt | 05_cs224r_offpolicy_actor_critic_2025.pdf |
| 6.txt | 06_cs224r_qlearning_2025.pdf |
| 7.txt | 07_cs224r_offline_rl_2025.pdf |
| 8.txt | 08_cs224r_reward_learning_2025.pdf |
| 9.txt | 09_cs224r-2025-rlhf.pdf |
| 10.txt | 10_cs224r-rl_for_reasoning_lecture.pdf |
| 11.txt | 11_cs224r_mbrl_2025.pdf |
| 12.txt | 12_cs224r_mtrl_gcrl_2025.pdf |
| 13.txt | 13_cs224r_metarl_2025.pdf |
| 14.txt | 14_cs224r_exploration_2025.pdf |
| 15.txt | 15_cs224r_hierarchy_2025.pdf |
| 16.txt | 16_cs224r_autonomy_2025.pdf |
| 17.txt | 17_rl_for_robotics.pdf |
| 18.txt | 18_cs224r_frontiers_how_to_research.pdf |

---

*This document preserves the exact instructions and workflow for reproducibility.*
