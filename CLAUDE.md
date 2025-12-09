# CLAUDE.md - Project Context for Claude Code

This file provides context for Claude Code when working on this project.

## Project Summary

This project generates comprehensive HTML tutorials for Stanford's CS224R Deep Reinforcement Learning course (Spring 2025). Tutorials are created by synthesizing PDF lecture slides and YouTube transcripts using Claude Code with Opus 4.5.

## Project Status: COMPLETE

All 18 tutorials have been generated and are located in the `tutorials/` directory.

## Directory Structure

```
cs224r_lecture_notes_comet/
├── CLAUDE.md              # This file - Claude Code context
├── README.md              # Main documentation
├── CONTRIBUTING.md        # Developer guide
├── TECHNICAL_SPEC.md      # Technical specifications
├── docs/
│   └── instructions.md    # Original prompts used
├── slides/                # 18 PDF lecture slides (source)
│   └── {NN}_*.pdf
├── transcripts/           # 18 TXT YouTube transcripts (source)
│   └── {N}.txt
└── tutorials/             # 18 HTML tutorials (output)
    ├── index.html         # Navigation homepage
    └── lecture_{NN}_*.html
```

## Key Commands

### PDF Text Extraction

```python
python -c "
import sys
sys.stdout.reconfigure(encoding='utf-8')
from pdfminer.high_level import extract_text
text = extract_text(r'slides/FILENAME.pdf')
print(text)
"
```

**Critical:** The `sys.stdout.reconfigure(encoding='utf-8')` line is required on Windows.

### File Pairing Logic

- Transcript `{N}.txt` pairs with PDF `{0N}_*.pdf` (for N < 10)
- Transcript `{N}.txt` pairs with PDF `{N}_*.pdf` (for N >= 10)
- Example: `9.txt` → `09_cs224r-2025-rlhf.pdf`

## Tutorial Generation Guidelines

When creating or updating tutorials:

1. **Read both sources**: PDF slide content + transcript
2. **Use MathJax**: Inline `\( \)`, display `\[ \]`
3. **Include all sections**:
   - Table of Contents
   - Main content with styled boxes (definition, intuition, algorithm, example, warning)
   - Homework problems with solutions (3-4 minimum)
   - Interview questions with answers (4-6 minimum)
   - Key takeaways
4. **Navigation**: Link to previous/next lectures and index.html
5. **Self-contained HTML**: Inline CSS, no external dependencies except MathJax CDN

## CSS Classes

| Class | Purpose | Colors |
|-------|---------|--------|
| `.definition` | Core concepts | Purple gradient |
| `.intuition` | Conceptual explanations | Pink gradient |
| `.warning` | Pitfalls | Orange/red gradient |
| `.key-takeaway` | Important points | Green gradient |
| `.algorithm` | Methods/pseudocode | Blue gradient |
| `.example` | Worked examples | Teal/pink light |
| `.problem` | Homework | White + red border |
| `.solution` | Answers | Gray + green border |

## Common Tasks

### Add a New Tutorial

1. Add PDF to `slides/` with naming `{NN}_{course}_{topic}_{year}.pdf`
2. Add transcript to `transcripts/` as `{N}.txt`
3. Generate HTML using same format as existing tutorials
4. Update navigation links in adjacent lectures
5. Add to `tutorials/index.html`

### Update Existing Tutorial

1. Read current HTML file
2. Make targeted edits preserving structure
3. Verify MathJax renders correctly

### Regenerate a Tutorial

```
Create a tutorial for Lecture N using slides/{NN}_*.pdf and transcripts/{N}.txt.
Follow the same format as the other tutorials in tutorials/.
```

## Quality Standards

Each tutorial should have:
- 5+ content sections
- 3-4 homework problems with detailed solutions
- 4-6 interview questions with answers
- 10+ key takeaways
- Working navigation links
- Properly rendered MathJax equations

## Dependencies

- Python 3.8+
- pdfminer.six (`pip install pdfminer.six`)
- Internet connection for MathJax CDN

## Reference Documentation

- `README.md` - Full project documentation
- `CONTRIBUTING.md` - How to extend the project
- `TECHNICAL_SPEC.md` - Exact technical specifications
- `docs/instructions.md` - Original prompts used

## Course Content Reference

| Lecture | Topic | Key Concepts |
|---------|-------|--------------|
| 1 | Introduction | MDP, policies, value functions |
| 2 | Imitation Learning | BC, DAgger, distribution shift |
| 3 | Policy Gradients | REINFORCE, baselines |
| 4 | Actor-Critic | A2C, GAE |
| 5 | Off-Policy AC | SAC, MaxEnt RL |
| 6 | Q-Learning | DQN, target networks |
| 7 | Offline RL | CQL, IQL, pessimism |
| 8 | Reward Learning | IRL, MaxEnt IRL |
| 9 | RLHF | Preferences, DPO |
| 10 | RL for Reasoning | GRPO, test-time compute |
| 11 | Model-Based RL | Dyna, MPC, MBPO |
| 12 | Multi-Task RL | HER, goal-conditioned |
| 13 | Meta-RL | MAML, context-based |
| 14 | Exploration | UCB, Thompson sampling |
| 15 | Hierarchical RL | Options, temporal abstraction |
| 16 | Autonomous RL | Reset-free, MEDAL |
| 17 | Robotics | Sim-to-real, RMA |
| 18 | Frontiers | Open problems, research methods |

---

*This file is read by Claude Code to understand project context. Keep it updated when making significant changes.*
