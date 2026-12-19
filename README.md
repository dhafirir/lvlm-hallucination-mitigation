# ICS 619 | Project | Mitigating Object Hallucination in Large Vision-Language Models

<p align="center">
  <img src="logo/LOGO-03.png" alt="King Fahd University of Petroleum & Minerals (KFUPM)" width="300" height="300">
</p>

Extract the archive. In a Python 3.11 environment with pip and venv, run these commands from the extracted folder.

    python -m pip install -r requirements.txt
    python -m jupyter lab

Open OTT_Advisor_Review.ipynb and run all cells in review mode for the aggregate count checks. No GPU or Drive access is required. PTI_Advisor_Local.ipynb defaults to downloading assets. For inspection only, read it without running all cells.

## After exporting results
Check export_check.txt for omissions. Open examples/OTT.html if present. For OTT scoring set ROOT = Path.cwd() in the notebook when running from the extracted folder, STORAGE = "local", MODE = "score", SWEEP = "both", PER_SPLIT = 1000. This needs both complete screens and the CRC 0.10 reference. For PTI use ROOT = Path.cwd() and MODE = "score". PTI downloads evaluator dependencies and annotations. Inspect existing scores under results/PTI/chair_evaluations without running code.

## Fresh inference
Use a separate empty ROOT for fresh generation on Linux or WSL2 with Git, Python 3.11 and an NVIDIA CUDA GPU. The notebooks download the model, COCO data and upstream code. Follow their setup sections. Do not reuse exported Colab working paths for inference. The starter contains code and aggregate results only. The Colab exporter adds saved outputs.
