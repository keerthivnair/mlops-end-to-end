# mlops-end-to-end

Keerthi V Nair, 2023BCD0010. CSS426 Lab 2, Experiment 7.

One workflow for unit test, training, validation, sample prediction and artifact upload on the Iris dataset.

    python -m pip install -r requirements.txt
    python -m pytest tests/test_app.py -v
    python src/train.py
    python -m pytest tests/test_model.py -v
    python src/predict.py
