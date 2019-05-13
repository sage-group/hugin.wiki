## Usage

Currently Hugin exposes two operations: `train` and `predict`.

### Training

Training can be started using the `train` subcommand of the `hugin` tool.
For example a simple call can be:

```bash
hugin train --config ./path/to/config.yaml
```

The `train` command can receive multiple commands, like:

 * `--split`: Path to a Yaml file containing references for input and validation data
 * `--input`: Override the input directory specified in the configuration file
 * `--config`: used to specify to the experiment configuration
 * `--keras-batch-size KERAS_BATCH_SIZE`: specify the batch size to be used by the Keras backend
 * `--keras-multi-gpu`: enable multi-gpu training
 * `--keras-gpus NUMBER`:  NUMBER >= 2 or list of integers, number of GPUs or list of GPU IDs on which to create model replicas. Specific for multi-gpu training.
 * `--keras-disable-cpu-merge`: Disable CPU merge. Specific for multi-gpu training
 * `--keras-enable-cpu-relocation`: Use CPU Relocation. Specific for multi-gpu training
 * `--job-dir`: Directory used for Google ML Engine jobs
 * `--switch-to-prefix`: Workaround for ML Engine issues

## Configuration

Experiment configuration is driven using specialised Yaml based configuration files. There are two types of experiment configurations [training](https://github.com/sage-group/hugin/wiki/Training-Configuration) and [prediction](https://github.com/sage-group/hugin/wiki/Prediction-Configuration).

### Image matching

### Input mapping