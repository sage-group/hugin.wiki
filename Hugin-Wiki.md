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
|**dataset_cache** | Path to yaml sample data file. Only if it does not exist, it shall be automatically created based on the properties from *data_source*. Please check that the containing folders exists. The tool does not create the corresponding folders recursively, only the sample **.yaml** file | path/to/sample_file.cache.yaml | mandatory
|**window_size**| List with two elements in the format [H,W], specifying the slice window size height(H)xweight(W) to be cropped from the original image|  [ 512, 512 ] | mandatory |
|**stride_size**| An integer specifying the stride to move the slicing window | 150 | mandatory |
|**random_seed**| To Do | 42 | To Do |
|**mapping**| To Do. No value| - | mandatory|
|**model_type** | Model type. Possible options are: ToDo| keras | mandatory|
| **model** | Model configuration properties. No value| - | mandatory |

### Data source (**data_source**) properties:

| Property name | Description| Example | Type |
| :---: | :---: | :---: | :---: |
| **kwds**| A set of specific mandatory and optional properties for *data_source*. No direct value. | - |mandatory |

### Kwds (**data_source** -> **kwds**) properties:
 
| Property name | Description| Example | Type |
| :---: | :---: | :---: | :---: |
|**data_pattern** | A regex pattern that must match all the possible image types and GT images that should be included in sampling. The regex should include named gropus *(?P<name>regex)*, in order to make image pattern easier to identify.| Regex pattern on Cityscape dataset```(?P<city>[A-Za-z_]+)_(?P<seq>[0-9]{6})_(?P<frame>[0-9]{6})_(?P<type>[0-9a-zA-Z_]+)\.png$'```| mandatory|
|**id_format** | Pattern to uniquely identify each image in the dataset, regardless of image type. Can be correlated with the named groups from *data_pattern*.| Id format pattern on Cityscape dataset ```'{city}_{seq}_{frame}'```| mandatory |
|**type_format**| Pattern to uniquely identify each image type in the dataset, for each image id (*id_format*). Can be correlated with the named groups from *data_pattern*.| Type format pattern on Cityscape dataset   ```'{type}'``` | mandatory |
|**input_source**| Path to training directory to extract training sampling images based on mathching *data_pattern* regex. |  path/to/training/folder | mandatory |
|**validation_source**| Path to validation data directory to extract validation sampling images ased on mathching *data_pattern* regex. If not specified, the validation data shall be extracted from the *input_source* directory.| path/to/validation/folder | optional|
|**randomise**| Boolean property (*True* or *False* values, default: *False*) to shuffle data before sampling. Applied on data extracted from  *input_source* directory.| True | optional|
|**randomise_training_datasets**| Boolean property (*True* or *False* values, default: *False*) to shuffle data before sampling. Applied on data extracted from  *input_source* directory. Useful when  *validation_source* is specified.| True | optional|
|**randomise_validation_datasets**| Boolean property (*True* or *False* values, default: *False*) to shuffle data before sampling. Applied on data extracted from  *validation_source* directory.| True | optional|
|**use_tensorflow_io**| Used for google. Default: False.To Do| True| optional|
|**cache_tensorflow_io**| Used for google. Default: False. To Do| True| optional |
|**rasterio_env**| To Do. No value| - | To Do|

### Mapping (**mapping**) properties:

| Property name | Description| Example | Type |
| :---: | :---: | :---: | :---: |
|**inputs**| List of lists in the format [image-type,channel-number], for the input source. The image-type, must correspond with one of the idetified **type_format** matching patterns. |   `  - ["leftImg8bit", 1] `| mandatory
|**target** | List of lists in the format [image-type,channel-number], for the GT. The image-type, must correspond with one of the idetified **type_format** matching patterns. The targe should be a class vector, that will be later on transformed into one hot encoded (catagorical vector)| `- ["gtFine_trainIds", 1]` | mandatory

