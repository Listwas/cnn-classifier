# Keras experiment notes

The image generators resize RGB images to 256 × 256 and rescale pixel values. Only the training split uses rotation, shifts, and horizontal flips. The batch size is 32 and the script sets NumPy and TensorFlow seeds to 42.

The simple, deeper, and batch-normalized CNNs each train for 20 epochs with Adam and binary cross-entropy. Keras tracks accuracy, recall, and precision. The script plots training and validation loss, accuracy, and recall, then applies a 0.5 threshold to report recall, precision, F1, balanced accuracy, and a confusion matrix for each network.

The test directory supplies both validation data during training and final evaluation. Check the printed `class_indices` before interpreting positive-class recall. The included PNG files are learning curves from an existing run. The dataset, saved models, and confusion matrices are not included.
