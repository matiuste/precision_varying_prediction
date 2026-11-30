# [SLT Workshop 2026] Precision-Varying Prediction (PVP): Robustifying ASR Systems Against Adversarial Attacks.

We propose a novel precision-randomization defense to improve the adversarial robustness of neural network-based ASR systems.
We show that variations in numerical precision can be used to detect adversarial examples and enhance model robustness.

This paper [Precision-Varying Prediction (PVP): Robustifying ASR Systems Against Adversarial Attacks](https://arxiv.org/abs/2305.17000) has been accepted to SLT Workshop 2026. A demo with a selection of benign, adversarial, and noisy data employed in our experiments is available online: [PVP Demo](https://matiuste.github.io/PVP_Demo/).
> With the increasing deployment of automated and agentic systems, ensuring the adversarial robustness of automatic speech recognition (ASR) models has become highly relevant.
> We observe that changing the numerical precision of an ASR model during inference reduces the likelihood of adversarial attacks to succeed.
> We take advantage of this fact to make models more robust simply by randomly sampling the precision during prediction.
> Moreover, this insight can be turned into an adversarial example detection strategy by implementing a simple Gaussian classifier that thresholds the differences between outputs of models run with different precision.
> To further enhance security boundaries, we combine the approach with an existing uncertainty-based defense mechanism, which forces adaptive adversaries to introduce highly perceptible noise to bypass detection.
> An experimental analysis across various ASR models, languages, and attack types demonstrates a significant increase in adversarial robustness, competitive detection capabilities, and resistance to adaptive threats.

## Prerequisites
Before running the scripts, the following tasks need to be completed:
1. SpeechBrain installation
2. Download dataset
3. Download pre-trained ASR models
4. Generate adversarial examples
   
#### 1. SpeechBrain installation
We analyze a variety of fully integrated PyTorch-based deep learning E2E speech engines using [SpeechBrain](https://github.com/speechbrain/speechbrain). 
Please refer to their website for instructions on how to install it.
We perform evaluations of our detectors using an NVIDIA A40 GPU with 48 GB of memory, along with ASR recipes from SpeechBrain version 0.5.14.

#### 2. Download datasets
We use the following large-scale speech corpus:
* [LibriSpeech (English)](https://www.openslr.org/12)
* [Common Voice 6.1 (German)](https://commonvoice.mozilla.org/en/datasets)

#### 3. Download pre-trained ASR models
Speechbrain models can be trained from scratch or pre-trained models ca be used:
* [wav2vec 2.0 with CTC trained on LibriSpeech](https://huggingface.co/speechbrain/asr-wav2vec2-librispeech)
* [seq2seq trained on LibriSpeech](https://huggingface.co/speechbrain/asr-crdnn-rnnlm-librispeech)
* [Transformer trained on LibriSpeech](https://huggingface.co/speechbrain/asr-transformer-transformerlm-librispeech)
* [wav2vec 2.0 with CTC trained on CommonVoice German](https://huggingface.co/speechbrain/asr-wav2vec2-commonvoice-de)
* [seq2seq trained on CommonVoice German](https://huggingface.co/speechbrain/asr-crdnn-commonvoice-de)
  
#### 4. Adversarial attacks
To generate Adversarial Examples, we utilized [RobustSpeech](https://github.com/RaphaelOlivier/robust_speech), a repository that contains a PyTorch implementation of all considered attacks in our paper.
You can refer to their website for instructions on how to generate adversarial examples or run the following script:

As an example, csv files for Librispeech corpus and its corresponding CW adversarial examples, along with the target transcription, are provided in the results folder. 

The data should be stored using the following folder structure:
```
data_set
└──librispeech
    ├── test-clean
    ├── cw
    ├── ...
└──cv-german
    ├── test-clean
    ├── cw
    ├── ...
```
## Running the experiments
The scripts below have been tested on a Transformer ASR model trained on LibriSpeech. You can download the pre-trained model. These scripts can be easily adjusted for any SpeechBrain recipe. 

```
python ....py hparams/transformer.yaml
```
We use the hyperparameter file just like in any SpeechBrain recipe. The default `attack_type` hyperparameter refers to the `CW` attack. Change this hyperparameter and csv files if testing another type of adversarial attack.

### Building and evaluating binary classifiers
```
python ....py -h

usage: ....py [-h] FOLDER_ORIG FOLDER_ADV

positional arguments:
  FOLDER_ORIG  Folder path that contains the characteristics of the benign examples.
  FOLDER_ADV   Folder path that contains the characteristics of the adversarial examples.```

options:
  -h, --help   show this help message and exit
```
Example for evaluating ... defense against CW attack:
```
python ....py ... .../CW/
```

### Citation
If you find value in this repository, please consider citing the preprint of our paper:
```bibtex
@misc{pizarro2026precisionvaryingpredictionpvprobustifying,
      title={{Precision-Varying Prediction (PVP): Robustifying ASR systems against adversarial attacks}}, 
      author={Matías Pizarro and Raghavan Narasimhan and Jonas Killian and Asja Fischer},
      year={2026},
      eprint={2603.22590},
      archivePrefix={arXiv},
      primaryClass={cs.LG},
      url={https://arxiv.org/abs/2603.22590}, 
}
```
