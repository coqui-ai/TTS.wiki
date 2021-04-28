# Implemeting New Models in 🐸 TTS

If you want to contribute a new model

- Implementing model layers.

    Implement layers for the new model under `TTS/tts/models/layers/new_model.py`

- Implementing layer tests.

    Each new layer needs to be unit tested. You can implement the tests under `TTS/tests/test_new_model_layers.py`. You
    can check other layer tests to be an example. Each test should at least create an instance of a layer and pass a
    random tensor as input then check the output values and shapes to be in the expected range.

- Implement the model.

    Implement the model under `TTS/tts/models/new_model.py`. You can check one of the other model implementations as an
    example. The Barebone model class should look like below.

    ```python
    import torch
    from torch import nn

    class NewModel(nn.Module):

        def __init__(self, num_chars, out_channels):
            super().__init__()
            pass

        def forward(self):
            pass

        def inference(self):
            pass

        def load_checkpoint(self, config, checkpoint_path ,eval=False):
            pass
    ```

    `forward()` is intended to be used at training and `inference()` is for inference time. This separation is
    important for models that behave differently at training and inference. `load_checkpoint()` is used to initialize
    the model from provided model config and checkpoint file.

- Define the model config.

    Each model requires to have a config file to define its runtime parameters. This file is used in both the training
    and inference time to initialize the model and run correctly. You can check other model configs to see examples.

- Implement the model tests.

    Implement the model tests under `TTS/tests/test_new_model.py`. The model tests need to verify the model output
    values and shapes. Also, the model should be checked if at training all the model weights are updated as oppose to
    any disconnection in the model implementation. This is done by creating a copy of the model before training
    iterations and compare the weights after a couple of training steps. You can check `test_tacotron_model.py` as an
    example.

- Try importing model checkpoints from the reference implementation. 

    If there is a reference implementation of your model, try loading a model exported from it to your implementation.
    It is the best approach to assert the consistency of your work. Also, check if each layer produces the same outputs
    with the same inputs compared to the reference implementation. 

    One easy way to do it is to use two different Jupyter Notebooks or IPython sessions side by side and compare these
    two models and layers. 

- Implement the model losses.

    Implement the model loss under `TTS/tts/layers/losses.py`. There should be a single class for each model that sets
    up the right combination of loss functions and calls them as needed. The loss class should return a dictionary in
    the following format.

    ```python
    loss_dict = {'loss': 0.5, 'loss_1': 0.25, 'loss_2':0.22, ...}
    ```

    Here ```loss_dict['loss']``` is the total loss that is used for the model optimization. The other values are the
    individual losses from each of the different loss functions used by the model. Please check the other loss
    implementations for a better understanding.

- Test the model loss class.

    Implement the test under `TTS/tests/test_new_model_layer.py`. Check the output value and shapes against the
    expected values and tensor shapes. Also, almost every loss function has a certain upper and lower bounds for
    certain inputs. Try checking these ranges too. For instance, if the predictions and the labels are the same the
    loss should be zero and this needs to be verified. 

- Add model initialization to the model factory.

    Add the model initialization to `setup_model()` under `TTS/tts/utils/generic_utils.py`. `setup_model()` is used to
    initialize the corresponding model given the model's config file.

- Implement the model training.

    Implement the model training script under `TTS/bin/train_new_model.py`. You can take `train_tacotron.py` as an
    example. Right now the way we abstract model training is far from being optimal but we plan to provide a
    `Trainer()` API soon to make this process easier.

    The training script should implement the following methods. `setup_loader()` to initialize the data loader.
    `format_data()` to format the samples fetched from the data loader. `train()` to train the model for an epoch.
    `evaluate()` to run validation steps on the validation data and generate new speech sampled for testing the model
    performance. `main()` to initialize the training run, setup the model, loss functions and optimizers, setup
    distributed training parameters and run the epoch loop which calls `train()` and `evaluation()` for each iteration.

- Test the model training script.

    It is a good practice to use a small set of instances to train the model just after you finish up the training
    script. We expect that the model overfit these samples fast and if it does, it indicates that things are fine at
    least for now until ML Gods say the otherwise.

- Train your first model.

    Train your first model with a dataset you can compare the results with the other models. LJSpeech is a good dataset
    which is commonly used by our models and the research community. 

- Write Docstrings.

    Write down some docstrings for your code. We use [Google
    Style](https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html) docstrings for this purpose.
    Make sure that each function you implement is documented with the right level of detail to enable others to
    understand the expected use, inputs, and outputs for the function. It is also a good practice to note the expected
    input, output tensor shapes for a function that does tensor computations.


You're done with the model implementation. It is time to promote your work. It is always good to write a blog post or
at least a tweet and let people know you work 💪.

