# AISR Lab Repository: Experiments 1 to 8

Laboratory work for **CSAI4014 Algorithms for Intelligent Systems and Robotics (AISR)**, B.Tech CSE (AI & ML), Semester VII, UPES Dehradun. Course teacher: Dr. Resham Raj Shivwanshi.

| Field | Details |
|---|---|
| Name | Arnav Patel |
| SAP ID | 500125142 |
| Roll No. | R2142231597 |
| Batch | B (B.Tech CSE AI & ML B2) |
| Lab partner | None (individual work) |

## Contents

| Folder | Experiment | Platform |
|---|---|---|
| `exp01-signals/` | 1. Time and frequency domain, and the pendulum | Python, NumPy, SciPy, Matplotlib (notebook) |
| `exp02-queens/` | 2. The eight queens problem | Python, Matplotlib |
| `exp03-search/` | 3. Breadth-first and depth-first search | Python, NumPy, Matplotlib |
| `exp04-hillclimb/` | 4. Hill climbing | Python, NumPy, Matplotlib |
| `exp05-rl/` | 5. Tabular Q-learning | Python, NumPy, Matplotlib |
| `exp06-neural/` | 6. A simple neural network (XOR, 2-4-1) | Python, NumPy, Matplotlib |
| `exp07-webots/` | 7. Reactive swarm and lidar navigation in Webots | Webots R2025a, Python |
| `exp08-xembody/` | 8. Cross-embodiment transfer (PyBullet) | Python 3.11, PyBullet, NumPy, scikit-learn |

Each folder holds its notebook or scripts, the observation CSV files, `figs/` (my own figures) and `environment.txt` (versions used).

## Folder layout

```
aisr-lab-500125142/
  README.md
  report/            final report (PDF and Word)
  exp01-signals/     exp01.ipynb   figs/   environment.txt
  exp02-queens/      exp02.ipynb   figs/   environment.txt
  exp03-search/      exp03.ipynb   figs/   environment.txt
  exp04-hillclimb/   exp04.ipynb   figs/   environment.txt
  exp05-rl/          exp05.ipynb   figs/   environment.txt
  exp06-neural/      exp06.ipynb   figs/   environment.txt
  exp07-webots/      tools/ (run_experiment.py, run_exp7_batch.py)
                     runs/*.csv   figs/   NOTES.md
  exp08-xembody/     results/*.csv   figs/   exercises/   NOTES.md
```

## How to reproduce

- **Experiments 1 to 6:** open the notebook in Jupyter or Kaggle and use Restart and Run All. Seeds are fixed, so results repeat.
- **Experiment 7:** install Webots R2025a and set `WEBOTS_HOME`, then from the project folder run `python tools\run_exp7_batch.py` to repeat all 25 runs. The runs are deterministic, so repeats are identical.
- **Experiment 8:** create the environment with `conda create -n aisr-xembody -c conda-forge python=3.11 pybullet numpy matplotlib scikit-learn pillow`, activate it, then run `python experiments/00_check_setup.py` (it should print SETUP OK) and the numbered scripts.

## Environment

- Experiments 1 to 6: Kaggle cloud notebook, Linux 6.18.55 (x86_64), Intel Xeon CPU at 2.20 GHz, Python 3.13.18, NumPy 2.1.3, SciPy 1.16.3, Matplotlib 3.10.0.
- Experiment 7: Windows 11 (build 10.0.26300), Python 3.12.8, Webots R2025a.
- Experiment 8: Windows 11 (build 10.0.26300), conda environment `aisr-xembody`, Python 3.11.18, PyBullet API 202010061, NumPy 2.4.6, Matplotlib 3.11.2, scikit-learn 1.9.1.

## Sources and AI use

Course material: the Laboratory Manual (Experiments 1 to 6), the Webots project (`README.md`, `GUIDE.md`) and the PyBullet cross-embodiment project (`README.md`, `MANUAL.md`). I used Claude (AI assistant by Anthropic) to help write code, explain concepts, fix a bug in the Experiment 7 run script and draft report text. I ran all programs myself and can explain every line. Full details are in Appendix B of the report.
