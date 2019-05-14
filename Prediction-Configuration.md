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