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

Experiment configuration is driven using specialised Yaml based configuration files.


### Training

### Global Options

| Property name | Description | Example | Type |
| :---: | :---: | :---: | :--: |
| **model_name** | The name of the model. This name shall be used to create a folder for checkpoints, logs and final model weights. | enet_cityscape | mandatory |
| **data_source** | To Do | !!python/object/apply:hugin.io.FileSystemLoader | mandatory |
|**dataset_cache** | Path to yaml sample data file. Only if it does not exist, it shall be automatically created based on the properties from *data_source*. Please check that the containing folders exists. The tool does not create the corresponding folders recursivelly, only the sample **.yaml** file | path/to/sample_file.cache.yaml | mandatory
|**window_size**| List with two elements in the format [H,W], specifying the slice window size height(H)xweight(W) to be cropped from the original image|  [ 512, 512 ] | mandatory |
|**stride_size**| An integer specifying the stride to move the slicing window | 150 | mandatory |
|**random_seed**| To Do | 42 | To Do |
|**mapping**| To Do. No value| - | mandatory|
|**model_type** | Model type. Possible options are: ToDo| keras | mandatory|
| **model** | Model configuration properties. No value| - | mandatory |


