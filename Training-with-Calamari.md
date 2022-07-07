All trainings are run from the working directory of AustrianNewspapers.

## Training on Linux

Trained models are available from https://ub-backup.bib.uni-mannheim.de/~stweil/tesstrain/calamari/.

### Training with CPU (AMD EPYC 7502 32-Core Processor, 64 GiB RAM)

The training process was interrupted manually after 100 steps.

```
time calamari-train --train PageXML --train.images "TrainingSet_ONB_Newseye_GT_M1+/*.tif" --val PageXML --val.images "ValidationSet_ONB_Newseye_GT_M1+/*.tif"
[...]
INFO     2022-05-23 18:34:57,423 tfaip.trainer.callbacks.logger: Start of epoch    1
 100/2665 [>.............................] - ETA: 19:28 - loss: 151.4249 - ctc-loss: 151.4249 - loss/mean_epoch: 151.4249 - CER: 1.0249
[...]
real	4m3.230s
user	29m56.892s
sys	3m35.661s
```

### Training with GPU (NVidia RTX A5000, 24 GiB RAM)

The training process was interrupted manually after 100 steps.

```
time calamari-train  --device.gpus 0 --train PageXML --train.images "TrainingSet_ONB_Newseye_GT_M1+/*.tif" --val PageXML --val.images "ValidationSet_ONB_Newseye_GT_M1+/*.tif"
(--best_models_dir data/frak2021)
[...]
INFO     2022-05-23 18:41:38,742 tfaip.trainer.callbacks.logger: Start of epoch    1
2022-05-23 18:41:42.194654: I tensorflow/stream_executor/cuda/cuda_dnn.cc:369] Loaded cuDNN version 8204
2022-05-23 18:41:44.164328: I tensorflow/stream_executor/cuda/cuda_blas.cc:1760] TensorFloat-32 will be used for the matrix multiplication. This will only be logged once.
 106/2665 [>.............................] - ETA: 2:19 - loss: 154.5983 - ctc-loss: 154.5983 - loss/mean_epoch: 154.5983 - CER: 1.0163
[...]
real	3m25.564s
user	10m2.160s
sys	1m32.504s
```

## Training on MacOS

### Installation

Create a Python user configuration file `~/.config/pip/pip.conf` with this content:
```
[global]
extra-index-url = https://digi.bib.uni-mannheim.de/pypi/
                  https://download.pytorch.org/whl/nightly/cpu
```

Then install the required Python packages:
```
pip install calamari-ocr
pip install tensorflow-metal
```

### Training with CPU (MacBook Pro M1, 16 GiB RAM)

The training process was interrupted manually after 100 steps.

```
time calamari-train --train PageXML --train.images "TrainingSet_ONB_Newseye_GT_M1+/*.tif" --val PageXML --val.images "ValidationSet_ONB_Newseye_GT_M1+/*.tif"
[...]
 102/2665 [>.............................] - ETA: 22:57 - loss: 151.8406 - ctc-loss: 151.8406 - loss/mean_epoch: 151.8406 - CER: 1.0193
[...]
532,89s user 86,63s system 431% cpu 2:23,73 total
```

### Training with GPU (MacBook Pro M1, 16 GiB RAM)

The training process was interrupted manually after 100 steps.

```
time calamari-train  --device.gpus 0 --train PageXML --train.images "TrainingSet_ONB_Newseye_GT_M1+/*.tif" --val PageXML --val.images "ValidationSet_ONB_Newseye_GT_M1+/*.tif"
(--best_models_dir data/frak2021)
[...]
INFO     2022-05-23 18:05:34,961 tfaip.trainer.callbacks.logger: Start of epoch    1
[...]
 103/2665 [>.............................] - ETA: 48:22 - loss: 153.9839 - ctc-loss: 153.9839 - loss/mean_epoch: 153.9839 - CER: 1.0141
441,12s user 82,42s system 249% cpu 3:30,17 total
```
