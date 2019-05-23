## Usage

Each training operation includes:
* pre-processing - actions applied to the input data
* model configuration - specify inputs and outputs, customize model training parameters

It is mandatory to prepare a training configuration YAML file, that sets the parameters for the training process. 

Starting the training step:

```hugin train --config /path/to/training_config.yaml --keras-batch-size 5```

The `--config` parameter is mandatory. This should be followed by the path to the training configuration file. <br/> 
The `--keras-batch-size` is optional. If not present, the training batch size is set from the configuration file.


An example can be found at *[hugin/etc/usecases/s2-forestry/train_terrasigna.yaml](https://github.com/sage-group/hugin/blob/0.1.x/etc/usecases/s2-forestry/train_terrasigna.yaml)*.

## Options

*  **model_name** - **Mandatory** parameter. The name of the model. This name shall be used to create a folder for checkpoints, logs, and final model weights. <br/>
Example: _test_terrasigna_unet_
* **data_source** - **Mandatory** parameter. This is a reference to the Hugin class that loads the input data set for the model. Hugin currently supports disk-based file system loading, loading the files from a specific directory (recursively) that respect a specific name pattern. <br/>
Value: _!!python/object/apply:hugin.io.FileSystemLoader_<br/><br/>
Additional options for the loader may be specified under **kwds** parameter.
    * **input_source** - **Mandatory parameter**. Path to input training directory to extract training sampling images based on matching the _data_pattern_ regex. The loader recursively iterate through all the inside directories for matching file names.<br/>
Example: /path/to/input_training/folder
    * **validation_source** - Optional parameter. Path to input validation directory to extract validation sampling images based on matching the _data_pattern_ regex. The loader recursively iterate through all the inside directories for matching file names.<br/>. Although not mandatory, it is *strongly reccomended* to include a validation source directory during the training process.
Example: /path/to/input_validation/folder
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
* **mapping** - **Mandatory parameter**. Includes a list of selected image types and channels (indexed from 1) for training. No direct value.
    * **inputs** - **Mandatory parameter**. List of lists in the format [image-type,channel-number], for the input source. The image-type, must correspond with one of the idetified type_format matching patterns.<br/>
Example: <br/>
-[B02_10m, 1]<br/>
         -[B02_10m, 2]<br/>
         -[B02_10m, 3]<br/>
    * **target** - **Mandatory parameter**. List of lists in the format [image-type,channel-number], for the GT. The image-type, must correspond with one of the idetified type_format matching patterns. The target should be a class vector image, that will be later on transformed into one hot encoded (catagorical vector).
Example: <br/>
-[B02_10m_GTI]<br/>
* **model_type** - **Mandatory parameter**. Model type. Curently Hugin supports two possible options: _keras_ or _sklearn_. <br/>
Example: keras
* **model** - **Mandatory parameter**. Model configuration properties. No direct value.
    * **model_builder** -  **Mandatory parameter**. Specify the model builder function, in the format **module:function_name**. <br/>
Example: _hugin.models.unet.unet:unet_
    * **options** - Optional parameter. Specify the options available to the model builder function. The available options depend on the function selected by the user.
    * **batch_size** - **Mandatory parameter**. Set batch size. Taken into consideration, only if `--keras-batch-size` parameters if missing.
    * **prefetch_queue_size** - Optional parameter. This option is used for controlling the amount of data that is prefetched from the data ingestion mechanism and it aims to continuously ensure enough data is available for the model training operations, particularly it is an optimization aiming to keep the GPU accelerator usage to the maximum possible.<br/>
Example: 10
    * **model_path** - **Mandatory parameter**. Path and name to store final weights. Personalize path based on the _model_name_ option, host or user. <br/>
Example: "path/to/folder/{model_name}/{hostname}-{user}.hdf5"
    * **loss** - **Mandatory parameter**. Name of the loss function to be used in training. Either Keras predefined loss functions or custom loss. <br/>
Example: _categorical_crossentropy_ or _!!python/name:spacenet.tools.loss.my_loss_
    * **load_only_weights** - Optional parameter. If a model already exists at the model_path specified and this is set to True the pre-trained model is loaded instead of initializing new weights. Default value: _False_. <br/>
Example: False
    * **log** - **Mandatory parameter**. Path to store training logs. Personalized path based on the _model_name_ option, host, and user. <br/>
Example: /path/to/models/{model_name}/logging-{hostname}.csv
    * **checkpoint** - **Mandatory parameter**. Training process checkpointing properties. No direct value.
        * **path** -  **Mandatory parameter**. Path to store intermediate model epoch weights. Personalize path based on the _model_name_ option, host, user or metrics.<br/>
Example: "path/to/folder/_checkpoints/%(model_name)s/%(hostname)s-%(user)s-{epoch:02d}.hdf5"
    * **train_epochs** - **Mandatory parameter**. The number of maximum epochs for training.<br/>
Example: 999
    * **swap_axes** - **Mandatory parameter**. Used to swap to (nchannel, dim1, dim2..) convention and viceversa.<br/>
Example: True
    * **metrics** - Optional parameter. List of metrics to be computed by the model during training. Hugin supports standard Keras metrics or user-defined metrics. <br/>
Example:<br/>
-accuracy<br/>
-!!python/name:hugin.tools.utils.my_metric
    * **format_converter** -  **Mandatory parameter**. The class used for representing the output of the model, converting a GT image to different formats. Additional parmeter is **num_classes**, default value = 2. <br/>
Example: _!!python/object/apply:hugin.io.CategoricalConverter_<br/>
Explanation: Converts a class vector image to a one-hot encoded (categorical) vector image.
    * **augment** - Optional parameter. Allows selected augmentation types to be applied on each input tile.
        * **operators** - **Mandatory parameter if _augment_ option exists**. Includes the desired augmentation modes. The following augmentation functions are supported, including their customization from [**imgaug**](https://imgaug.readthedocs.io/en/latest/) module.
            * **Fliplr** - Will flip/mirror horizontally a percentage of the input images. This operator is applied to the output as well as the input. 
            * **Flipud** - Will flip/mirror vertically a percentage of the input images. This operator is applied to the output as well as the input.
            * **Dropout** - Sets a certain fraction of pixels to zero/no data values. This operator can work on a channel by channel basis and if a tuple is used it will sample the probability from the given range
            * **Sharpen** - Sharpens the images and overlays the result with the original image. As parameters, we can have alpha which can take the form of a value or tuple denoting if only the original image is visible (0) or only the sharpened image us visible (1).
            * **Crop** - This augmentation cuts or crops away pixels at the sides of the image. This allows to cut out sub-images. The number of pixels to cut off may be defined in absolute or percent of the image size. The latter version is preferred in the case of multiple inputs. 
            * **CropAndPad** - This augmentation crops/pads images by defined amounts in pixels or percentage (relative to the input size). Cropping removes pixels at the sides. The padding adds pixels to the sides. There are several supported padding modes; constant, edge, linear_map, maximum, median, minimum, reflect, symmetric, wrap.
            * **CourseDropout** - Augmenter that sets rectangular areas to zero/no data. These areas can have a large size. It should be noted that currently course dropout area sizes are correlated. If we define a large area all areas will most likely be large.
            * **Affine** - This wraps a series of affine transformation that is applied to the input images: scale (scaling the image by a factor represented by a float or a tuple on both x and y-axis), rotate (rotation happens from the center of the image, expected values range from 0 to 360), translate_percent (translation in percent with respect to x and y where 0 represents no change and 0.5 is half of the image height/width), shear (shear the image in degrees from 0 to 360)
          * **ElasticTransformation** - Augmentation has two main parameters alpha and sigma.  The first parameter controls the strength of the displacement while the latter controls the smoothness of the displacement 
          * **GaussianBlur** - Blurs images using Gaussian kernels.  There are other blur augmentation such as AverageBlur, MedianBlur, MotionBlur, and BilateralBlur which can be used interchangeably. The parameter sigma denotes the standard deviation of the gaussian blur. Larger numbers result in more large-scale blurring which is much slower.
          * **Multiply** - Multiply all pixels in an image with a specific value. It can be applied per every channel of the input image. MultiplyElementwise is a similar augmentation with the difference that neighboring pixels can be multiplied by different values.
          * **Custom->operators** - Custom augmentation operators can be included into the augmentation sequence as callbacks. They have to be able to accept a dictionary as input and as output.
        * **random_order** - **Mandatory parameter if _augment_ option exists**. If True, the selected augmentation operation will be applied in a random order, otherwise, they will be applied in sequential order as they were defined.\<br>
Example: True
    * **optimiser** - Optional parameter. Optimizer function to be used by the model. Default: Adam optimizer. 
 [List](https://keras.io/optimizers/) of predefined Keras optimizers.
    * [**early_stopping**](https://keras.io/callbacks/) - Optional parameter. Stop training when a monitored quantity has stopped improving. Supports Keras early stopping documented parameters.
    * [**adaptive_lr**](https://keras.io/callbacks/) - Optional parameter. Reduce the learning rate when a metric has stopped improving. Models often benefit from reducing the learning rate by a factor of 2-10 once learning stagnates. This callback monitors a quantity and if no improvement is seen for a 'patience' number of epochs, the learning rate is reduced.
Optimizer function to be used by the model. Supports Keras adaptive learning rate documented parameters. <br/br>
Example: 
```yaml 
    early_stopping:
        monitor: val_loss
        patience: 10
        verbose: 0
        mode: auto 
```      
```yaml 
    adaptive_lr:
        monitor: val_loss
        factor: !!float 0.1
        patience: 3
        verbose: 1
        epsilon: !!float 1e-4
        mode: min
```    

