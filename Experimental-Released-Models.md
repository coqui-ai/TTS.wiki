
## English
| TTS Models        |Dataset | Commit            | Audio Sample  | Details |
| ------------- |:------:|:-----------------:|:--------------|:--------|
| [Tacotron2](https://drive.google.com/open?id=10ymOlWHutqTtfDYhIbHULn2IKDKP0O9m) | LJSpeech | [branch](https://github.com/mozilla/TTS/tree/20a6ab3) |  --- | [Details](https://github.com/mozilla/TTS/issues/346) |
|[Tacotron2 DDC](https://drive.google.com/drive/folders/1Y_0PcB7W6apQChXtbt6v3fAiNwVf4ER5?usp=sharing)| LJSpeech | [72a6ac5](https://github.com/mozilla/TTS/tree/72a6ac5) | [voice samples](https://erogol.github.io/ddc-samples/) | Trained with DDC and includes PyTorch, Tensorflow and TFLite models. Check [Colab notebooks](https://github.com/mozilla/TTS/wiki/TTS-Notebooks-and-Tutorials) or [`notebooks`](https://github.com/mozilla/TTS/tree/master/notebooks) folder.|
|[Glow-TTS](https://drive.google.com/drive/folders/1gsjRYx4rdSHmyUjgHl1xkP0QRkteC03p?usp=sharing)| LJSpeech | [08394e4](https://github.com/mozilla/TTS/tree/08394e4) | --- | [Details](https://github.com/mozilla/TTS/issues/500#issuecomment-696470485). Sample [notebook](https://colab.research.google.com/drive/1NC4eQJFvVEqD8L4Rd8CVK25_Z-ypaBHD?usp=sharing)|
|[Multi-Speaker-Tacotron2](https://drive.google.com/drive/folders/1wGpFgHBHahgCgUrmjxpjK80Reb1Uh5V_?usp=sharing)|VCTK|[4873601](https://github.com/mozilla/TTS/tree/4873601)| [Colab notebook](https://colab.research.google.com/drive/1t0TFC3vqU1nFow5p5FTPjtkT6rFJOSsB?usp=sharing) | Multi-Speaker TTS model with Tacotron2/ |
|[Multi-Speaker-Tacotron2 DDC](https://drive.google.com/drive/folders/1HggGhpYszc4H2fmbxfMM4wCAMNaUKdQH?usp=sharing)|VCTK|[2136433](https://github.com/mozilla/TTS/tree/2136433)| [Colab notebook](https://colab.research.google.com/drive/1-xI9HiG5B-APnwe7KQwtOBPp1gggg-jZ?usp=sharing) | Multi-Speaker TTS model with Tacotron2 and Double Decoder Consistency. |
|[Tacotron2 with Dynamic Conv Attention](https://drive.google.com/file/d/1qevpGRVHPmzfiRBNuugLMX62x1k7B5vK/view?usp=sharing)| LJSpeech | [4132240](https://github.com/mozilla/TTS/tree/4132240)| [Colab notebook](https://colab.research.google.com/drive/1uV2CD1hWx5FGUrcIQjdZfI717AMj8-kP?usp=sharing) | Tacotron2 with Dynamic Convolutional Attention. |
|[Glow-TTS](https://drive.google.com/drive/folders/1zDI4MNy7g0EEzj8ln6e5e333R7Th-uHS?usp=sharing)|LJSpeech|[4132240](https://github.com/mozilla/TTS/tree/4132240)|[Colab notebook](https://colab.research.google.com/drive/1NC4eQJFvVEqD8L4Rd8CVK25_Z-ypaBHD?usp=sharing)| Glow-TTS as in the paper.|

<br>

| Speaker Encoder Models |Dataset | Commit |
| ------------- |:------:|:-----------------:|
|[Speaker-Encoder-iter25k](https://drive.google.com/open?id=1CwXxwm0qKk2lcPL_4EQDirD8XMyvHIqR)| LibriSpeech | ... | 
|[Speaker-Encoder](https://drive.google.com/drive/folders/15oeBYf6Qn1edONkVLXe82MzdIi3O_9m3?usp=sharing) by [@mueller91](https://github.com/mueller91) | LibriTTS + VCTK + VoxCeleb + CommonVoice| ... |

<br>

| Vocoder Models |Dataset | Commit | Details |
| :-------------  |:------:|:------:|:-------|
|[ParallelWaveGAN](https://drive.google.com/drive/folders/1Mnr6pjls5GCNoEB1sXseyC-WLcvnByXE)| LJSpeech | 72a6ac5| Trained using `TTS.vocoder`. It produces better results than MelGAN model but it is slightly slower. Check [`notebooks`](https://github.com/mozilla/TTS/tree/master/notebooks) for testing.|
|[Multi-Band MelGAN](https://drive.google.com/drive/folders/1XeRT0q4zm5gjERJqwmX5w84pMrD00cKD?usp=sharing)| LJSpeech | 72a6ac5| Trained using `TTS.vocoder`. It is the fastest vocoder model. Check [`notebooks`](https://github.com/mozilla/TTS/tree/master/notebooks) for testing.|
|[WaveRNN models](https://github.com/erogol/WaveRNN)|||go to [repo](https://github.com/erogol/WaveRNN) for the models. (Soon to be deprecated)|
|[Full-Band MelGAN](https://drive.google.com/drive/folders/1LKAKOWqtUpiWr2Go3j5DFEFpUoQbW24C?usp=sharing)|LibriTTS|c514628|Trained using ```TTS.vocoder```. Generic vocoder that can sample any voice. Sampling rate 24Khz. To use with a different sampling rate follow this [issue](https://github.com/mozilla/TTS/issues/520).|
|[Universal WaveGrad]()|LibriTTS|[2136433](https://github.com/mozilla/TTS/tree/2136433)|Trained using `TTS.vocoder`. Generic vocoder that can sample any voice. Original Sampling rate 24Khz. To use with a different sampling rate follow this [issue](https://github.com/mozilla/TTS/issues/520).|
|[Universal HifiGAN](https://drive.google.com/drive/folders/1_TmA2ramp42jhqGhFEn_Vivyo65uH8MV) | LibriTTS | - | |

<br/>

### Simple packaging - self-contained package that runs an HTTP API for a pre-trained TTS model

How to use:

1. Create a fresh virtual environment with Python 3.6
1. `$ apt-get install espeak libsndfile1`
1. `$ pip install python_package_url_from_table_below`
1. `$ python -m TTS.server.server`
1. Open http://localhost:5002

| Model | Dataset | Python package | nginx/uWSGI config files |
| ----- |:-------:|:--------------:|:------------------------:|
|[Tacotron 2 + Forward Attention + PWGAN](https://github.com/mozilla/TTS/issues/345) | LJSpeech | [TTS-0.0.1+92aea2a-py3-none-any.whl](https://github.com/reuben/TTS/releases/download/ljspeech-fwd-attn-pwgan/TTS-0.0.1+92aea2a-py3-none-any.whl) | [tts-nginx-uwsgi.zip](https://github.com/reuben/TTS/releases/download/ljspeech-fwd-attn-pwgan/tts-nginx-uwsgi.zip)|

The server is a Flask application. For deployment with multiple workers see the nginx/uWSGI config files also linked in the table above. Pass `--use_cuda 1` to use GPUs when available.

<br/>

## Spanish

| TTS Models        |Dataset | Commit            | Audio Sample  | Details |
| ------------- |:------:|:-----------------:|:--------------|:--------|
| [Tacotron2 DDC](https://drive.google.com/drive/folders/1HxFUHQl6REh8CifOXL8IMlIyR9SDVcdu?usp=sharing) | MAI-Labs | [48a40c4](https://github.com/mozilla/TTS/tree/48a40c4) |  --- | Model [Details](https://github.com/mozilla/TTS/issues/346) and [Colab Notebook.](https://colab.research.google.com/drive/1u_16ZzHjKYFn1HNVuA4Qf_i2MMFB9olY?usp=sharing) |

## French

| TTS Models        |Dataset | Commit            | Audio Sample  | Details |
| ------------- |:------:|:-----------------:|:--------------|:--------|
| [Tacotron2 DDC](https://colab.research.google.com/drive/16T5avz3zOUNcIbF_dwfxnkZDENowx-tZ?usp=sharing) | MAI-Labs | [f09defa](https://github.com/mozilla/TTS/tree/f09defa) |  --- | Model [Details](https://github.com/mozilla/TTS/issues/539) and [Colab Notebook.](https://colab.research.google.com/drive/16T5avz3zOUNcIbF_dwfxnkZDENowx-tZ?usp=sharing) |

<br/>

## German
[German Model Colab Example](https://colab.research.google.com/drive/1SPl226SwzrfMZltrVagIXya_ax4CsMh-?usp=sharing)

<br/>

## Portuguese
[model details](https://github.com/mozilla/TTS/issues/160) by @Edresson