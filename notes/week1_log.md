# Week 1 log

## Environment
- Day 1 (Windows): Python 3.12, venv, Jupyter, GitHub repo
- Moved to Ubuntu on Dec 23: Python 3.14, PyTorch <version> (CPU), TensorLy <version>

## Day 2: Charnet rerun
- Baseline test accuracy: 91.32% (matches the report's PyTorch figure)
- Best compressed model: 91.34% (layer 2, rank 128). 1 image of 5198 = 0.02%, so this is noise
- Fixes: data path, kruskal_to_tensor -> cp_to_tensor, weights_only=False for the old .pth

## PyTorch 2.x: what's new to me
- <bullet 1>
- <bullet 2>
- <bullet 3>
- <bullet 4>
- <bullet 5>
