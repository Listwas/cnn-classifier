# Brain Tumor Classification with Keras

A coursework experiment comparing three convolutional networks on binary brain tumor image classification. It tracks recall alongside accuracy because the dataset is imbalanced.

<details open>
<summary>Training and validation curves</summary>

![Loss, accuracy, and recall for the simple CNN](simpleCNN.png)
![Loss, accuracy, and recall for the deeper CNN](deeperCNN.png)
![Loss, accuracy, and recall for the CNN with batch normalization](batchNormCNN.png)

</details>

## Results

The checked-in curves show final validation accuracy of about 90% for the simple CNN, 80% for the deeper CNN, and 61% for the batch-normalized CNN. The last model finished with about 100% validation recall while its validation loss rose. These values are approximate readings from the plots. The script uses the test directory for validation and final evaluation, so the scores do not represent a separate holdout evaluation.

## Tech stack

Python, TensorFlow/Keras, NumPy, Matplotlib, Seaborn, and scikit-learn.

## Run locally

Create a Python 3.12 environment. Supply the original dataset separately, arranged under `drive/MyDrive/BrainTumorDataset/train/` and `drive/MyDrive/BrainTumorDataset/test/` relative to the repository root. Each split needs one subdirectory per class.

```sh
python -m venv .venv
. .venv/bin/activate
python -m pip install tensorflow numpy matplotlib seaborn scikit-learn pillow
python main.py
```

See the [experiment notes](docs/DEVELOPMENT.md) for preprocessing, training, and evaluation details.
