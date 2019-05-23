## Usage
Each predict operation includes:
* pre-processing - actions applied to the input data, which should be consistent with the pre-processing steps applied during training
* model configuration - specify inputs models to be loaded (locations), there can be any number of models that can be used to create an ensemble prediction
It is mandatory to prepare a prediction configuration YAML file, that sets the parameters for the prediction process. 

Starting the prediction step:

```hugin predict --ensemble-config /path/to/predict_config.yaml --input-dir /path/to/input_dir/ --output-dir /path/to/output_dir/```

The `--ensemble-config` parameter is mandatory and so is the `--input_dir`. This should be followed by the path to the prediction configuration file. 

An example can be found at *[hugin/etc/usecases/s2-forestry/predict_ftr_terrasigna.yaml](https://github.com/sage-group/hugin/blob/0.1.x/etc/usecases/s2-forestry/predict_ftr_terrasigna.yaml)*.

## Options

* **data_source** - **Mandatory** parameter. This is a reference to the Hugin class that loads the input data set for the model. Hugin currently supports disk-based file system loading, loading the files from a specific directory (recursively) that respect a specific name pattern. <br/>
Value: _!!python/object/apply:hugin.io.FileSystemLoader_<br/><br/>
Additional options for the loader may be specified under **kwds** parameter.
  * **data_pattern** - **Mandatory** parameter. A regex pattern that must match all the possible image types and ground truth (GT) images that should be included in the sampling. The regex should include named groups _(?P<group_name>regex)_, in order to make the image name pattern easier to identify. <br/>
Example: _'(?P<name>[0-9A-Za-z_]+)__(?P<idx>[A-Za-z0-9_\.]+)_(?P<type>B.*)\.tif$'_ <br/>
Explanation: A match for the pattern is: _S2A_OPER_MSI_L1C_TL_SGS__20170519T130610_A009957_T34TFQ_N02.05_B01_60m.tif_ <br/> **name** = _S2A_OPER_MSI_L1C_TL_SGS <br/> **idx** = 20170519T130610_A009957_T34TFQ_N02.05 <br/> **type** = B01_60m