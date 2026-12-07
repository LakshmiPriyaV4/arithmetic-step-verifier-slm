# Step-Gated Arithmetic Verifier

A small language model writes a solution **one step at a time**. Python (SymPy) checks each step. A wrong step is rewritten with a hint, up to 3 tries. If it still fails, the problem is marked **unresolved**. Python never writes or fixes a step, so the accuracy is the model's own.

**Scope:** arithmetic only.
**Models:** Qwen2.5-Math-1.5B-Instruct and SmolLM2-1.7B-Instruct.
**Hardware:** free Google Colab T4 GPU.

## How it works

1. The model writes one step (for example `Step 3: 8000 + 2000 = 10000`).
2. Python recomputes the step.
3. Correct: the step is kept and the model writes the next one.
4. Wrong: the model rewrites the step with a hint (up to 3 tries).
5. After 3 failed tries the problem is marked unresolved and stops.
6. The final answer is scored. No Answer line counts as wrong.

Hint types compared: none, "this step is wrong", type of mistake (main), and type + right value (assisted, reported separately because it gives away the answer).

## Data

- 420 generated problems (3 to 30 calculation steps, 60 per length)
- GSM8K test problems, ids 0 to 99
- 67 shared problems for the hint comparison and sampling baselines
- ProcessBench (GSM8K part, 400 human-labelled solutions) as an outside check of the checker

## Main results

| Model | Data | Greedy | With loop | Fixed / broken |
|---|---|---|---|---|
| Qwen2.5-Math-1.5B | Generated (420) | 37.9% | 40.5% | 11 / 0 |
| SmolLM2-1.7B | Generated (420) | 12.6% | 14.3% | 8 / 1 |
| Qwen2.5-Math-1.5B | GSM8K (100) | 58% | 58% | 0 / 0 |
| SmolLM2-1.7B | GSM8K (100) | 35% | 35% | 1 / 1 |

- Checker precision is about 99%. Coverage of wrong answers is limited (about 55-68% on generated problems, 12-19% on GSM8K) because most errors are wrong plans, loops or cut-offs, not arithmetic slips.
- About 70% (Qwen) and 68% (SmolLM2) of rejected steps were repaired within 3 tries.
- The loop costs about 0.8-0.9x the tokens of one greedy answer. Sampled answers cost about 7-8x.
- ProcessBench: no false alarm on 193 correct solutions. The checker can judge 37% of steps and finds the exact first wrong step in 6% of wrong solutions.
- The gains are small and within noise. No hint type is clearly better.

## Files

| File | What it is |
|---|---|
| `arithmetic_stepgate(final_copy).ipynb` | Main notebook (Cells 1-15) |
| `fianl_results.json` | Final saved results (filtered, both models) |
| `*.csv` | Per-problem tables |
| `accuracy_vs_steps_v2_fixed_title.png` | Accuracy against problem length |

## How to run

1. Open `arithmetic_stepgate(final_copy).ipynb` in Google Colab and choose a **T4 GPU** runtime.
2. Run the cells from top to bottom. Cell 1 holds all settings.
3. Optional dry run (no GPU): set `SIMULATE = True` in Cell 1. This uses a fake student, so the numbers mean nothing. Set it back to `False` and restart the runtime before real runs.
4. Progress is saved after every chunk. If Colab disconnects, run the cell again and it resumes.
5. Do not change `PER_BUCKET` when resuming, because the problem ids would change.

## Limitations

- Small test sets and one run per setting. SmolLM2's loop gave different results on 151 of 420 generated problems between two runs.
- Generated problems come from templates. Only the first 100 GSM8K problems were used.
- Arithmetic only. A step with a right calculation but a wrong plan passes the checker.
- Some GSM8K notation issues remain (leading minus, variables, "1/2" notation).
- PRM800K was not run (downloads failed).

## Requirements

Python, SymPy, Hugging Face Transformers, PyTorch, pandas, NumPy, matplotlib. [Add exact versions.]



