# AIDev Dataset Challenge — Testing Behavior of AI Coding Agents

## Overview
This project analyzes the **AIDev dataset** to study whether AI coding agents (e.g., GitHub Copilot, OpenAI Codex, Claude Code, Cursor, Devin) contribute tests in their pull requests.  
We compute a **test-to-code churn ratio** for each PR and compare across agents.

This work was prepared as part of the PhD application assessment for **Michigan Technological University**.

---

## Research Question
> *Do AI coding agents contribute tests in their PRs, and how does this vary across agents?*

---

## Dataset
We use the curated subset of the **AIDev dataset** [Li et al., 2025]:
- **33,596 pull requests** across **2,807 repositories** (>100 GitHub stars).
- Tables: `pull_request` (metadata) and `pr_commit_details` (commit-level file changes).
- Available at [Hugging Face](https://huggingface.co/datasets/hao-li/AIDev).

---

## Methodology
- Identify test files by filename patterns (`/tests/`, `test_*.py`, `*_test.js`, etc.).
- Compute **Test Ratio**:  
  ```
  Test Ratio = (test additions + deletions) / (total additions + deletions)
  ```
- Aggregate results at the PR and agent level.

---

## Results
- **Total PRs analyzed:** 33,580  
- **PRs with tests:** 13,153 (~39.2%)  
- **Key findings:**
  - Most PRs have *zero* test contributions (Figure 1).  
  - Copilot rarely adds tests, while Codex shows the highest ratio (~0.30).  
  - Claude Code and Devin fall in the middle (0.15–0.20).  

**Figure 1.** Distribution of test-to-code churn ratio.  
**Figure 2.** Average test ratio by agent.  

---

## Repository Contents
- `notebook.ipynb` → Jupyter notebook with full analysis.  
- `aiddev_test_ratios.csv` → Processed dataset with per-PR test ratios.  
- `report.pdf` → Short technical report with figures and discussion.  

---

## How to Reproduce
```bash
# Install dependencies
pip install datasets pandas matplotlib

# Run the notebook
jupyter notebook notebook.ipynb
```

---

## Citation
If referencing the dataset:
```
Li, H., Zhang, H., & Hassan, A. E. (2025). 
AIDev: Studying AI Coding Agents on GitHub. Preprint.
```
