## Usage

Each training operation includes:
* pre-processing - actions applied to the input data
* model configuration - specify inputs and outputs, customize model training parameters

It is mandatory to prepare a training configuration YAML file, that sets the parameters for the training process. 

Starting the training step:

```hugin train --config /path/to/training_config.yaml```

The `--config` parameter is mandatory. This should be followed by the path to the training configuration file. 

An example can be found at *[hugin/etc/usecases/s2-forestry/train_terrasigna.yaml](https://github.com/sage-group/hugin/blob/0.1.x/etc/usecases/s2-forestry/train_terrasigna.yaml)*.

## Options

*  **model_name** - **Mandatory** parameter. The name of the model. This name shall be used to create a folder for checkpoints, logs, and final model weights. <br/>
Example: _test_terrasigna_unet_
* **data_source** - **Mandatory** parameter. This is a reference to the Hugin class that loads the input data set for the model. Hugin currently supports disk-based file system loading, loading the files from a specific directory (recursively) that respect a specific name pattern. <br/>
Value: _!!python/object/apply:hugin.io.FileSystemLoader_<br/><br/>
Additional options for the loader may be specified under **kwds** parameter.
    * **input_source** - **Mandatory parameter**. Path to input training directory to extract training sampling images based on matching the _data_pattern_ regex. The loader recursively iterate through all the inside directories for matching file names.<br/>
Example: /path/to/input_training/folder
    * **data_pattern** - **Mandatory** parameter. A regex pattern that must match all the possible image types and ground truth (GT) images that should be included in the sampling. The regex should include named groups _(?P<group_name>regex)_, in order to make the image name pattern easier to identify. <br/>
Example: _'(?P<name>[0-9A-Za-z_]+)__(?P<idx>[A-Za-z0-9_\.]+)_(?P<type>B.*)\.tif$'_ <br/>
Explanation: A match for the pattern is: _S2A_OPER_MSI_L1C_TL_SGS__20170519T130610_A009957_T34TFQ_N02.05_B01_60m.tif_ <br/> **name** = _S2A_OPER_MSI_L1C_TL_SGS <br/> **idx** = 20170519T130610_A009957_T34TFQ_N02.05 <br/> **type** = B01_60m
    * **id_format** - **Mandatory parameter**. A pattern to uniquely identify each image in the dataset, regardless of image type. The loader groups the images based on the value of the _id_format_. It can be correlated with the named groups from data_pattern.<br/>
Example: _'{name}-{idx}'_<br/>
    * **type_format** - **Mandatory parameter**. A pattern to uniquely identify each image type in the dataset, for each image id (id_format). It can be correlated with the named groups from data_pattern. <br/>
Example: _'{type}'_<br/>
Explanation: For the following image names, based on the _id_format_ and _type_format_ the groups are:
_S2A_OPER_MSI_L1C_TL_SGS__20170519T130610_A009957_T34TFQ_N02.05_B01_60m.tif_ <br/>
_S2A_OPER_MSI_L1C_TL_SGS__20170519T130610_A009957_T34TFQ_N02.05_B02_10m.tif_ <br/>
_S2A_OPER_MSI_L1C_TL_SGS__20170519T130610_A009957_T34TFQ_N02.05_B02_10m_GTI.tif_ <br/>
_S2A_OPER_MSI_L1C_TL_SGS__20170519T130610_A009957_T34TFQ_N02.03_B01_60m.tif_ <br/>
_S2A_OPER_MSI_L1C_TL_SGS__20170519T130610_A009957_T34TFQ_N02.03_B01_60m_GTI.tif_ <br/><br/>
```yaml
- _S2A_OPER_MSI_L1C_TL_SGS__20170519T130610_A009957_T34TFQ_N02.05:
 { 
   B01_60m: S2A_OPER_MSI_L1C_TL_SGS__20170519T130610_A009957_T34TFQ_N02.05_B01_60m.tif,
   B02_10m: S2A_OPER_MSI_L1C_TL_SGS__20170519T130610_A009957_T34TFQ_N02.05_B02_10m.tif,
   B02_10m_GTI: S2A_OPER_MSI_L1C_TL_SGS__20170519T130610_A009957_T34TFQ_N02.05_B02_10m_GTI.tif
 }
- S2A_OPER_MSI_L1C_TL_SGS__20170519T130610_A009957_T34TFQ_N02.03:
{
  B01_60m: S2A_OPER_MSI_L1C_TL_SGS__20170519T130610_A009957_T34TFQ_N02.03_B01_60m.tif,
  B01_60m_GTI: S2A_OPER_MSI_L1C_TL_SGS__20170519T130610_A009957_T34TFQ_N02.03_B01_60m_GTI.tif
} 
```
* **dataset_cache** - **Mandatory parameter**. Path to YAML sample data file, containing the input files selected for training. Only if it does not exist, it shall be automatically created based on the properties from _data_source_. Please check that the containing folders exist. The tool does not create the corresponding folders recursively, only the sample .yaml file
* **window_size**  - **Mandatory parameter**. List with two elements in the format [W, H], specifying the slice window size weight(W)xheight(H) to be cropped from the original image. Useful if the model to train is built for a specific input image size. <br/>
Example: [ 256, 256 ]
* **stride_size**  - **Mandatory parameter**.  An integer specifying the stride to move the slicing window across the input image. <br/>
Example: 100
* **random_seed** - **Mandatory parameter**. An integer used to ensure the deterministic behaviour of the training process. The _random_seed_ is used at the random initialization of the model weights. <br/>
Example: 42
* **mapping** - **Mandatory parameter**. Includes a list of selected image types and channels (indexed from 1) for training. 
    * **inputs** - **Mandatory parameter**. List of lists in the format [image-type,channel-number], for the input source. The image-type, must correspond with one of the idetified type_format matching patterns.<br/>
Example: <br/>
-[B02_10m, 1]<br/>
         -[B02_10m, 2]<br/>
         -[B02_10m, 3]<br/>
 * **target** - **Mandatory parameter**. List of lists in the format [image-type,channel-number], for the GT. The image-type, must correspond with one of the idetified type_format matching patterns. The target should be a class vector image, that will be later on transformed into one hot encoded (catagorical vector).
Example: <br/>
-[B02_10m_GTI]<br/>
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


***
