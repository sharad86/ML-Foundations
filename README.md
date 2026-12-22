# ML Foundations

## Lab sequence

| Lab | Chapters | Topics |
| --- | --- | --- |
| [01](Lab01.ipynb) | 1–2, start of 3 | Examples, features, labels, leakage, weights, bias, error and MAE |
| [02](Lab02.ipynb) | 3–4 | Loss, derivatives, gradient descent, learning rates and convergence |
| [03](Lab03.ipynb) | 5–6 | Generalization, train/validation/test splits, model fit, interactions and distribution shift |
| [04](Lab04.ipynb) | 7–8, with a recap of 1–6 | Linear regression and baselines, binary logistic regression and threshold metrics, then multiclass softmax and macro recall |

Work through the notebooks in numeric order. Lab 04 starts with a regression recap, then covers Chapter 7 binary classification with sigmoid, cross-entropy, gradients, L2 and cost-based thresholds. It closes with Chapter 8 multiclass classification using one-hot labels, softmax, cross-entropy, score and weight gradients, and per-class evaluation.

## First-time setup on macOS or Linux

Use a Python installation with venv. Tested locally with Python 3.9.6. For a new installation use Python 3.11 or 3.12.

```sh
git clone --branch codex/ml-foundations-lab01 https://github.com/sharad86/ML-Foundations.git
cd ML-Foundations
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip check
```

## Start a session

From the repository root in a new terminal, run

```sh
source .venv/bin/activate
python -m notebook
```

1. Keep Terminal running. If the browser does not open, copy the local URL printed by Jupyter into Chrome. Keep the token private.
2. Open Lab 01 to start the sequence, or select the lab you want to continue. Select Python 3 if prompted. Run the setup cell with Shift+Enter.
3. Work downward with Shift+Enter. Predict the result before running each worked example. Edit each **Your response** cell by double-clicking it. Press Shift+Enter to render it and save with Cmd+S or Ctrl+S.
4. Use Kernel → Restart Kernel and Run All Cells to check reproducibility. Save, then stop the server with Ctrl+C in Terminal and confirm when prompted.

## Lab 04 data and questions

Each fixed synthetic CSV contains 600 examples with a predefined split of 360 train, 120 validation and 120 test rows. No downloads or API keys are needed after setup. IDs identify rows only. Fit preprocessing on training data, select settings on validation data and reserve test results for the final audit.

1. **Signup latency** — In [signup_latency.csv](data/signup_latency.csv), predict actual_latency_ms from payload_kb and high_load_at_arrival (0 or 1). Compare a median baseline, payload alone, additive load and a load interaction. Check gradient descent against least squares and investigate the changed test load mix.
2. **Bulk orders** — In [grocery_orders.csv](data/grocery_orders.csv), use starting_cart_items and past_average_order_items to predict is_bulk. Compare penalties and thresholds using validation loss and business costs.
3. **Basket size** — Use the same inputs to predict order_class. Small means 1–9 final items, Standard 10–19 and Bulk 20 or more. final_items and both outcome labels are unavailable at prediction time. Check softmax gradients and compare macro recall with accuracy.

## Run without a browser

With the environment active in the repository root, run

```sh
python -m jupyter nbconvert --execute --to notebook Lab04.ipynb --output Lab04.executed.ipynb
```

The executed copy is ignored by Git. The original notebook ships without outputs so you can work through each prediction first.
