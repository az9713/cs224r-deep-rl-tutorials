# Contributing Guide

This document provides detailed instructions for future developers who want to extend, modify, or maintain this project.

## Table of Contents

1. [Understanding the Workflow](#understanding-the-workflow)
2. [Adding New Tutorials](#adding-new-tutorials)
3. [Updating Existing Tutorials](#updating-existing-tutorials)
4. [HTML Template Reference](#html-template-reference)
5. [Quality Checklist](#quality-checklist)
6. [Common Modifications](#common-modifications)

---

## Understanding the Workflow

### Overview

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   PDF Slides    │────▶│                  │────▶│  HTML Tutorial  │
│  (slides/*.pdf) │     │   Claude Code    │     │ (tutorials/*.html)│
└─────────────────┘     │   (Opus 4.5)     │     └─────────────────┘
                        │                  │
┌─────────────────┐     │                  │
│   Transcripts   │────▶│                  │
│(transcripts/*.txt)    └──────────────────┘
└─────────────────┘
```

### Process Steps

1. **Input Preparation**: PDF slides + TXT transcripts
2. **Content Extraction**: pdfminer.six extracts PDF text
3. **Content Synthesis**: Claude combines sources + adds knowledge
4. **HTML Generation**: Single self-contained HTML file per lecture

### Why This Architecture?

- **Self-contained HTML**: Each file works standalone (no build step)
- **MathJax CDN**: Avoids local LaTeX compilation
- **Inline CSS**: No external stylesheets to manage
- **No JavaScript dependencies**: Except MathJax for rendering

---

## Adding New Tutorials

### Scenario 1: Adding a New Lecture

When a new lecture is added to the course:

#### Step 1: Obtain Materials

```bash
# Add PDF slide to slides/
# Naming convention: {NN}_{course}_{topic}_{year}.pdf
mv new_lecture.pdf slides/19_cs224r_new_topic_2025.pdf

# Add transcript to transcripts/
# Naming: {N}.txt
mv transcript.txt transcripts/19.txt
```

#### Step 2: Generate Tutorial

Start Claude Code session:

```bash
cd cs224r_lecture_notes_comet
claude
```

Use this prompt:

```
Create a tutorial for Lecture 19 using the same format and rigor as the existing tutorials.

Source files:
- PDF: slides/19_cs224r_new_topic_2025.pdf
- Transcript: transcripts/19.txt

Follow the exact same structure as the other tutorials:
1. Table of Contents
2. Main content with definitions, intuitions, algorithms, examples
3. Homework problems with detailed solutions
4. Interview questions with answers
5. Key takeaways for exam memorization
6. Navigation links to adjacent lectures

Use MathJax for all LaTeX equations. Use the same CSS classes (definition, intuition, warning, key-takeaway, algorithm, example).
```

#### Step 3: Update Navigation

Update `lecture_18_frontiers.html`:
- Change "Final Lecture" span to link to lecture 19

Update `tutorials/index.html`:
- Add new lecture card
- Update statistics

#### Step 4: Verify

- Open in browser
- Check MathJax rendering
- Verify all navigation links
- Run through homework problems

### Scenario 2: Adding Supplementary Materials

For guest lectures, review sessions, etc.:

```bash
# Use descriptive naming
tutorials/supplement_review_session.html
tutorials/guest_lecture_openai.html
```

Add to index.html under a new "Supplementary" section.

---

## Updating Existing Tutorials

### When to Update

- Course content changes
- Errors found in math or explanations
- New research makes content outdated
- Formatting improvements needed

### Update Process

#### For Minor Fixes

Edit the HTML file directly:

```bash
# Use any text editor
code tutorials/lecture_05_off_policy_actor_critic.html
```

#### For Major Rewrites

Use Claude Code:

```
Please update tutorials/lecture_05_off_policy_actor_critic.html.

The following changes are needed:
1. [Describe changes]
2. [Describe changes]

Keep the same structure and formatting as the current file.
```

### Version Tracking

Add a comment at the end of the HTML file:

```html
<!--
Version History:
- v1.0 (2025-12-09): Initial creation
- v1.1 (2025-12-15): Fixed equation in Section 3.2
- v1.2 (2026-01-10): Added new homework problem
-->
```

---

## HTML Template Reference

### Basic Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lecture N: Topic | CS224R Deep RL</title>

    <!-- MathJax for LaTeX -->
    <script src="https://polyfill.io/v3/polyfill.min.js?features=es6"></script>
    <script id="MathJax-script" async
        src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>

    <style>
        /* CSS styles here */
    </style>
</head>
<body>
    <!-- Navigation -->
    <nav class="nav-links">
        <a href="lecture_XX.html">&larr; Previous: Title</a>
        <a href="index.html">Home</a>
        <a href="lecture_YY.html">Next: Title &rarr;</a>
    </nav>

    <!-- Main heading -->
    <h1>Lecture N: Topic Title</h1>

    <!-- Table of Contents -->
    <div class="toc">
        <h3>Table of Contents</h3>
        <ul>
            <li><a href="#section1">1. Section One</a></li>
            <!-- ... -->
        </ul>
    </div>

    <!-- Content sections -->
    <h2 id="section1">1. Section One</h2>
    <!-- Content with styled boxes -->

    <!-- Homework -->
    <h2 id="homework">Homework Problems</h2>
    <div class="problem">
        <h4>Problem 1: Title</h4>
        <p>Problem statement...</p>
        <div class="solution">
            <h4>Solution</h4>
            <p>Solution content...</p>
        </div>
    </div>

    <!-- Interview Questions -->
    <h2 id="interview">Interview Questions</h2>
    <div class="interview-question">
        <h4>Question 1: Title</h4>
        <p>Question and answer...</p>
    </div>

    <!-- Key Takeaways -->
    <h2 id="key-takeaways">Key Takeaways</h2>
    <div class="key-takeaway">
        <h4>Summary Points</h4>
        <ul>
            <li>Point 1</li>
            <!-- ... -->
        </ul>
    </div>

    <!-- Footer Navigation -->
    <nav class="nav-links">
        <a href="lecture_XX.html">&larr; Previous: Title</a>
        <a href="index.html">Home</a>
        <a href="lecture_YY.html">Next: Title &rarr;</a>
    </nav>
</body>
</html>
```

### CSS Classes Reference

#### Content Boxes

```css
/* Definition box - Purple gradient */
.definition {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    padding: 20px;
    border-radius: 10px;
    margin: 20px 0;
}

/* Intuition box - Pink gradient */
.intuition {
    background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
    color: white;
    padding: 20px;
    border-radius: 10px;
    margin: 20px 0;
}

/* Warning box - Orange/red gradient */
.warning {
    background: linear-gradient(135deg, #ff9a56 0%, #ff6b6b 100%);
    color: white;
    padding: 20px;
    border-radius: 10px;
    margin: 20px 0;
}

/* Key takeaway box - Green gradient */
.key-takeaway {
    background: linear-gradient(135deg, #11998e 0%, #38ef7d 100%);
    color: white;
    padding: 20px;
    border-radius: 10px;
    margin: 20px 0;
}

/* Algorithm box - Blue gradient */
.algorithm {
    background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
    color: white;
    padding: 20px;
    border-radius: 10px;
    margin: 20px 0;
}

/* Example box - Light teal/pink */
.example {
    background: linear-gradient(135deg, #a8edea 0%, #fed6e3 100%);
    color: #333;
    padding: 20px;
    border-radius: 10px;
    margin: 20px 0;
    border-left: 5px solid #667eea;
}
```

#### Problem/Solution Boxes

```css
.problem {
    background: white;
    padding: 25px;
    border-radius: 10px;
    margin: 25px 0;
    box-shadow: 0 3px 15px rgba(0,0,0,0.1);
    border-left: 5px solid #e74c3c;
}

.solution {
    background: #f8f9fa;
    padding: 20px;
    border-radius: 8px;
    margin-top: 15px;
    border-left: 4px solid #27ae60;
}
```

### MathJax Usage

#### Inline Math

```html
The policy is denoted \(\pi_\theta(a|s)\) where \(\theta\) are parameters.
```

#### Display Math

```html
The objective function is:
\[
J(\theta) = \mathbb{E}_{\tau \sim \pi_\theta}\left[\sum_{t=0}^{T} \gamma^t r(s_t, a_t)\right]
\]
```

#### Common RL Notation

| Concept | LaTeX | Renders As |
|---------|-------|------------|
| Policy | `\pi_\theta(a|s)` | π_θ(a|s) |
| Value function | `V^\pi(s)` | V^π(s) |
| Q-function | `Q^\pi(s,a)` | Q^π(s,a) |
| Advantage | `A^\pi(s,a)` | A^π(s,a) |
| Expectation | `\mathbb{E}` | E |
| Gradient | `\nabla_\theta` | ∇_θ |
| Trajectory | `\tau` | τ |
| Discount | `\gamma` | γ |
| KL divergence | `D_{KL}(p \| q)` | D_KL(p‖q) |

---

## Quality Checklist

Before committing any changes, verify:

### Content Quality

- [ ] All mathematical notation is consistent
- [ ] Equations render correctly in MathJax
- [ ] Explanations are clear and accurate
- [ ] No placeholder text left behind
- [ ] Sources cited where appropriate

### Technical Quality

- [ ] HTML is valid (no unclosed tags)
- [ ] All internal links work
- [ ] Navigation points to correct lectures
- [ ] CSS classes are applied correctly
- [ ] No console errors in browser

### Completeness

- [ ] Table of Contents matches section headings
- [ ] All sections have content
- [ ] At least 3-4 homework problems
- [ ] At least 4-6 interview questions
- [ ] Key takeaways section complete

### Cross-Browser Testing

- [ ] Chrome renders correctly
- [ ] Firefox renders correctly
- [ ] Safari renders correctly (if available)
- [ ] Mobile responsive (check on phone or dev tools)

---

## Common Modifications

### Adding a New CSS Style

Add to the `<style>` section:

```css
.new-box-type {
    background: linear-gradient(135deg, #color1 0%, #color2 100%);
    color: white; /* or #333 for light backgrounds */
    padding: 20px;
    border-radius: 10px;
    margin: 20px 0;
    box-shadow: 0 4px 15px rgba(r, g, b, 0.3);
}
```

### Adding Code Blocks

```html
<pre><code class="python">
def policy_gradient_loss(log_probs, rewards):
    """Compute REINFORCE loss."""
    return -torch.mean(log_probs * rewards)
</code></pre>
```

With syntax highlighting (requires highlight.js):

```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.7.0/styles/default.min.css">
<script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.7.0/highlight.min.js"></script>
<script>hljs.highlightAll();</script>
```

### Adding Images

Store in `tutorials/images/`:

```html
<figure>
    <img src="images/algorithm_diagram.png" alt="Algorithm flowchart" style="max-width: 100%;">
    <figcaption>Figure 1: Algorithm overview</figcaption>
</figure>
```

### Adding Collapsible Sections

```html
<details>
    <summary><strong>Click to expand: Detailed Proof</strong></summary>
    <div style="padding: 15px; background: #f8f9fa; margin-top: 10px;">
        <p>Proof content here...</p>
    </div>
</details>
```

### Adding Interactive Quizzes

Basic approach (no JavaScript):

```html
<div class="quiz">
    <p><strong>Quick Check:</strong> What is the main advantage of SAC over DDPG?</p>
    <details>
        <summary>Show Answer</summary>
        <p>SAC uses maximum entropy regularization, which encourages exploration and makes training more stable.</p>
    </details>
</div>
```

---

## File Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| Tutorial | `lecture_{NN}_{topic}.html` | `lecture_05_off_policy_actor_critic.html` |
| Slide | `{NN}_{course}_{topic}_{year}.pdf` | `05_cs224r_offpolicy_actor_critic_2025.pdf` |
| Transcript | `{N}.txt` | `5.txt` |
| Image | `lecture_{NN}_{description}.png` | `lecture_05_sac_diagram.png` |
| Supplement | `supplement_{topic}.html` | `supplement_review.html` |

---

## Debugging Tips

### MathJax Not Rendering

1. Check browser console for errors
2. Verify internet connection (CDN requirement)
3. Check for unescaped special characters in LaTeX
4. Ensure delimiters are correct: `\( \)` for inline, `\[ \]` for display

### Layout Issues

1. Use browser dev tools (F12) to inspect elements
2. Check for unclosed HTML tags
3. Verify CSS class names match exactly
4. Test responsive design with device toolbar

### Broken Links

```bash
# Find all links in tutorials
grep -r "href=" tutorials/*.html | grep -v "http"
```

---

## Contact and Resources

- **Course Website**: https://cs224r.stanford.edu/
- **Claude Code**: https://github.com/anthropics/claude-code
- **MathJax Docs**: https://docs.mathjax.org/
- **pdfminer.six**: https://pypi.org/project/pdfminer.six/

---

*This guide was created to eliminate documentation and technical debt, ensuring future developers can maintain and extend this project without external assistance.*
