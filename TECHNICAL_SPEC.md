# Technical Specification

This document provides exact technical details for replicating and maintaining the CS224R tutorial generation system.

---

## System Requirements

### Hardware

- **Minimum RAM**: 8 GB (16 GB recommended for concurrent operations)
- **Storage**: 500 MB for project files
- **Internet**: Required for Claude Code API and MathJax CDN

### Software Stack

| Component | Version | Purpose |
|-----------|---------|---------|
| Python | 3.8+ | PDF text extraction |
| pdfminer.six | 20221105+ | PDF parsing library |
| Claude Code | Latest | AI-powered code generation |
| Claude Model | claude-opus-4-5-20251101 | Tutorial generation |

### Installation Commands

```bash
# Python package
pip install pdfminer.six

# Claude Code (follow official installation)
# See: https://github.com/anthropics/claude-code
```

---

## File Specifications

### PDF Slides

| Property | Specification |
|----------|---------------|
| Format | PDF 1.4+ |
| Total files | 18 |
| Total size | 188 MB |
| Naming | `{NN}_{course}_{topic}_{year}.pdf` |
| Source | https://cs224r.stanford.edu/ |

#### Complete File List

```
01_cs224r_intro_2025.pdf
02_cs224r_imitation_2025.pdf
03_cs224r_policy_gradients_2025.pdf
04_cs224r_actor_critic_2025.pdf
05_cs224r_offpolicy_actor_critic_2025.pdf
06_cs224r_qlearning_2025.pdf
07_cs224r_offline_rl_2025.pdf
08_cs224r_reward_learning_2025.pdf
09_cs224r-2025-rlhf.pdf
10_cs224r-rl_for_reasoning_lecture.pdf
11_cs224r_mbrl_2025.pdf
12_cs224r_mtrl_gcrl_2025.pdf
13_cs224r_metarl_2025.pdf
14_cs224r_exploration_2025.pdf
15_cs224r_hierarchy_2025.pdf
16_cs224r_autonomy_2025.pdf
17_rl_for_robotics.pdf
18_cs224r_frontiers_how_to_research.pdf
```

### Transcripts

| Property | Specification |
|----------|---------------|
| Format | Plain text (UTF-8) |
| Total files | 18 |
| Total size | 1.1 MB |
| Naming | `{N}.txt` (1-18) |
| Source | YouTube transcripts |

#### Transcript Format

```
Transcript

0:00
0:05
Welcome to lecture one of CS 224R...
0:12
Today we'll be covering...
```

- Timestamps in `M:SS` or `MM:SS` format
- One timestamp per line
- Spoken content on following lines

### HTML Tutorials

| Property | Specification |
|----------|---------------|
| Format | HTML5 |
| Total files | 18 + 1 index |
| Total size | 808 KB |
| Naming | `lecture_{NN}_{topic}.html` |
| Encoding | UTF-8 |

#### Complete File List with Sizes

```
lecture_01_introduction.html         53,279 bytes
lecture_02_imitation_learning.html   41,262 bytes
lecture_03_policy_gradients.html     34,937 bytes
lecture_04_actor_critic.html         33,110 bytes
lecture_05_off_policy_actor_critic.html 42,554 bytes
lecture_06_q_learning.html           35,765 bytes
lecture_07_offline_rl.html           36,253 bytes
lecture_08_reward_learning.html      32,420 bytes
lecture_09_rlhf.html                 32,729 bytes
lecture_10_rl_reasoning.html         30,675 bytes
lecture_11_model_based_rl.html       47,168 bytes
lecture_12_multi_task_rl.html        43,100 bytes
lecture_13_meta_rl.html              44,964 bytes
lecture_14_exploration.html          57,664 bytes
lecture_15_hierarchical_rl.html      51,559 bytes
lecture_16_autonomy.html             49,107 bytes
lecture_17_robotics.html             55,139 bytes
lecture_18_frontiers.html            64,186 bytes
index.html                           ~10,000 bytes
```

---

## PDF Extraction Method

### Command Template

```python
python -c "
import sys
sys.stdout.reconfigure(encoding='utf-8')
from pdfminer.high_level import extract_text
text = extract_text(r'slides/{filename}.pdf')
print(text)
"
```

### Critical Notes

1. **UTF-8 Reconfiguration**: Essential on Windows to handle special characters
   ```python
   sys.stdout.reconfigure(encoding='utf-8')
   ```

2. **Raw String for Path**: Use `r'path'` to handle backslashes on Windows

3. **Timeout**: Allow up to 120 seconds for large PDFs

### Example Output

```
Introduction to Deep Reinforcement Learning

CS 224R

1

What is Reinforcement Learning?

An agent interacting with an environment...
[slide content continues]
```

---

## Claude Code Integration

### Session Configuration

| Setting | Value |
|---------|-------|
| Model | claude-opus-4-5-20251101 |
| Context Window | ~200K tokens |
| Tools Used | Read, Write, Glob, Bash |

### Tool Usage Patterns

#### Finding PDF Files

```
Tool: Glob
Pattern: slides/{NN}*.pdf
Example: slides/09*.pdf → slides/09_cs224r-2025-rlhf.pdf
```

#### Reading Transcripts

```
Tool: Read
Path: transcripts/{N}.txt
```

#### Extracting PDF Text

```
Tool: Bash
Command: python -c "..." (see PDF Extraction Method)
Timeout: 120000 ms
```

#### Writing Tutorials

```
Tool: Write
Path: tutorials/lecture_{NN}_{topic}.html
Content: [Full HTML content]
```

### Parallel Operations

Claude Code executes independent operations in parallel:

```
Parallel Group 1:
├── Glob: slides/{NN}*.pdf
└── Read: transcripts/{N}.txt

Sequential (after Glob):
└── Bash: python pdfminer extraction

Final:
└── Write: tutorials/lecture_{NN}_{topic}.html
```

---

## HTML Output Specification

### Document Structure

```
<!DOCTYPE html>
├── <html lang="en">
│   ├── <head>
│   │   ├── <meta charset="UTF-8">
│   │   ├── <meta viewport>
│   │   ├── <title>
│   │   ├── <script> (MathJax polyfill)
│   │   ├── <script> (MathJax)
│   │   └── <style> (inline CSS)
│   └── <body>
│       ├── <nav class="nav-links"> (top navigation)
│       ├── <h1> (lecture title)
│       ├── <div class="toc"> (table of contents)
│       ├── <h2 id="section"> (content sections)
│       │   ├── <div class="definition">
│       │   ├── <div class="intuition">
│       │   ├── <div class="algorithm">
│       │   ├── <div class="example">
│       │   └── <div class="warning">
│       ├── <h2 id="homework">
│       │   └── <div class="problem">
│       │       └── <div class="solution">
│       ├── <h2 id="interview">
│       │   └── <div class="interview-question">
│       ├── <h2 id="key-takeaways">
│       │   └── <div class="key-takeaway">
│       └── <nav class="nav-links"> (bottom navigation)
```

### Required External Resources

| Resource | URL | Purpose |
|----------|-----|---------|
| MathJax Polyfill | `https://polyfill.io/v3/polyfill.min.js?features=es6` | Browser compatibility |
| MathJax 3 | `https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js` | LaTeX rendering |

### CSS Color Palette

| Class | Primary Color | Secondary Color | Text |
|-------|---------------|-----------------|------|
| definition | #667eea | #764ba2 | white |
| intuition | #f093fb | #f5576c | white |
| warning | #ff9a56 | #ff6b6b | white |
| key-takeaway | #11998e | #38ef7d | white |
| algorithm | #4facfe | #00f2fe | white |
| example | #a8edea | #fed6e3 | #333 |
| problem | white | - | #333 |
| solution | #f8f9fa | - | #333 |

---

## MathJax Configuration

### Script Tags (Required)

```html
<script src="https://polyfill.io/v3/polyfill.min.js?features=es6"></script>
<script id="MathJax-script" async
    src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
```

### Delimiters

| Type | Delimiter | Example |
|------|-----------|---------|
| Inline | `\( ... \)` | `\(\pi_\theta(a|s)\)` |
| Display | `\[ ... \]` | `\[J(\theta) = ...\]` |

### Common Macros Used

```latex
% Expectation
\mathbb{E}

% Probability
\mathbb{P}

% Real numbers
\mathbb{R}

% Gradient
\nabla_\theta

% KL Divergence
D_{KL}(p \| q)

% Argmax/Argmin
\arg\max_\theta
\arg\min_\theta
```

---

## Quality Metrics

### Content Requirements per Tutorial

| Component | Minimum | Typical |
|-----------|---------|---------|
| Sections | 5 | 8-12 |
| Definition boxes | 3 | 5-8 |
| Intuition boxes | 3 | 5-8 |
| Algorithm boxes | 1 | 2-4 |
| Example boxes | 2 | 4-6 |
| Homework problems | 3 | 4 |
| Interview questions | 4 | 6 |
| Key takeaways | 5 | 10-15 |
| Equations (display) | 5 | 15-30 |
| Equations (inline) | 20 | 50-100 |

### File Size Guidelines

| Lecture Type | Size Range |
|--------------|------------|
| Introduction | 50-55 KB |
| Core Methods | 30-45 KB |
| Advanced Topics | 45-60 KB |
| Final/Comprehensive | 60-70 KB |

---

## Error Handling

### PDF Extraction Errors

| Error | Cause | Solution |
|-------|-------|----------|
| `UnicodeDecodeError` | Missing UTF-8 config | Add `sys.stdout.reconfigure(encoding='utf-8')` |
| `PDFSyntaxError` | Corrupted PDF | Re-download from source |
| `FileNotFoundError` | Wrong path | Verify file exists with Glob |
| Timeout | Large/complex PDF | Increase timeout to 180000 ms |

### MathJax Rendering Errors

| Symptom | Cause | Solution |
|---------|-------|----------|
| Raw LaTeX shown | No internet | Check CDN connection |
| Missing symbols | Wrong delimiter | Use `\( \)` or `\[ \]` |
| Broken layout | Unescaped HTML | Escape `<`, `>`, `&` in math |

### HTML Validation Errors

| Error | Cause | Solution |
|-------|-------|----------|
| Unclosed tag | Missing `</div>` | Validate with W3C validator |
| Invalid nesting | Block in inline | Use proper HTML structure |
| Broken link | Wrong href | Verify all `lecture_*.html` exist |

---

## Reproducibility Checklist

To fully reproduce this project:

1. [ ] Python 3.8+ installed
2. [ ] pdfminer.six installed (`pip install pdfminer.six`)
3. [ ] Claude Code CLI installed and configured
4. [ ] Anthropic API key with Opus 4.5 access
5. [ ] 18 PDF slides in `slides/` directory
6. [ ] 18 transcript files in `transcripts/` directory
7. [ ] Initial prompt from `docs/instructions.md` ready
8. [ ] Continuation prompt ready for batch processing
9. [ ] Resume prompt ready for context overflow

### Expected Generation Time

| Component | Time |
|-----------|------|
| Single tutorial | 3-5 minutes |
| All 18 tutorials | 60-90 minutes |
| Including interruptions | 2-3 hours |

### API Usage Estimate

| Metric | Per Tutorial | Total Project |
|--------|--------------|---------------|
| Input tokens | ~50K | ~900K |
| Output tokens | ~15K | ~270K |
| Total tokens | ~65K | ~1.2M |

---

## Versioning

### Current Version

- **Project**: 1.0
- **Claude Model**: claude-opus-4-5-20251101
- **MathJax**: 3.x (CDN latest)
- **pdfminer.six**: 20221105+

### Compatibility Notes

- MathJax 3.x is not backward compatible with 2.x
- Claude model versions may produce different outputs
- pdfminer.six API is stable across recent versions

---

*This specification is designed to eliminate all technical debt and enable exact reproduction of the project.*
