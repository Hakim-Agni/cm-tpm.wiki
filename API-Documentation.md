## Welcome to the API documentation of **cm-tpm**!

This document contains the following:
- [An API Overview](https://github.com/Hakim-Agni/cm-tpm/wiki/API-Documentation#api-overview) of the package.
- [The CMImputer Class](https://github.com/Hakim-Agni/cm-tpm/wiki/API-Documentation#cmimputer), including a full list of parameters.
- [All methods/functions](https://github.com/Hakim-Agni/cm-tpm/wiki/API-Documentation#methods) that can be called.
- [Several Examples](https://github.com/Hakim-Agni/cm-tpm/wiki/API-Documentation#examples) showcasing various features of the package.

---
# API Overview

The main entry point is the `CMImputer` class. This class is used for all functionalities of the package.


### Features

The `CMImputer` class offers the following core features:
- Fitting a CM-TPM
- Performing imputation on missing data using a trained CM-TPM
- Scikit-learn compatible
- Various configurable hyperparameters

The `CMImpter` class also included several additional features:
- Automatic pre-processing, including support for categorical and ordinal data
- Saving and loading CM-TPMs
- Support for common datatypes (ndarrays, pandas dataframes, Python lists) and common file types (csv, xlsx, parquet, feather)
- Built-in evaluation functions
- Debugging options


---
# CMImputer

```python
class cm_tpm.CMImputer(*, settings='custom', missing_values=nan, n_components_train=256, n_components_impute=2048, latent_dim=4, top_k=None, lo=False, 
 pc_type='factorized', imputation_method='expectation', ordinal_features=None, max_depth=5, custom_net=None, hidden_layers=4, neurons_per_layer=512, 
 activation='LeakyReLU', batch_norm=True, dropout_rate=0.1, skip_layers=True, max_iter=100, batch_size_train=1024, batch_size_impute=256, tol=1e-4, 
 patience=10, lr=0.001, weight_decay=0.01, use_gpu=True, random_state=None, verbose=0, copy=True, keep_empty_features=False)
``` 
<p align="right"><a href="https://github.com/Hakim-Agni/cm-tpm/blob/master/src/cm_tpm/_cm.py#L15">source</a></p>

Imputation for completing missing values using Continuous Mixtures of Tractable Probabilistic Models (CM-TPM), a framework created by [Correia et al. (2023)](https://arxiv.org/abs/2209.10584).

A CM-TPM is trained using input data, which involves learning the parameters of a neural network that outputs TPM structures and parameters. The trained CM-TPM is used to impute missing values by either optimizing the missing values or by using the properties of the TPM components. 

For more details, please refer to the original article or the thesis (link coming soon) corresponding to this package.


### Parameters:

- **settings** : *{'custom', 'fast', 'balanced', 'precise'}, default='custom'*  
&emsp; The hyperparameters settings to use for the model.  
&emsp; - 'custom' : Allows custom hyperparameters by setting them manually.  
&emsp; - 'fast' : Prioritizes speed over accuracy. Use when speed is most important.  
&emsp; - 'balanced' : Balances accuracy and speed. The default parameter settings. Suitable for general use.  
&emsp; - 'precise' : Focuses on accuracy, with less regard to speed. Use when accuracy matters the most.  
- **missing_values** : *int, float, str, np.nan or list, default=np.nan*  
&emsp; The placeholder(s) for missing values in the input data. All instances of **missing_values** will be imputed.  
- **n_components_train** : *int, default=256*  
&emsp; Number of components to use in the mixture model during training. Values that are a power of 2 are preferred.  
- **n_components_impute** : *int or None, default=2048*  
&emsp; Number of components to use in the mixture model during imputation. Values that are a power of 2 are preferred.  
&emsp; If None, it uses the same number of components as used during training.  
- **latent_dim** : *int, default=4*  
&emsp; Dimensionality of the latent variable.  
- **top_k** : *int or None, default=None*  
&emsp; The number of components to use for efficient learning. If None, all components are used.  
- **lo** : *bool, default=False*  
&emsp; Whether to use latent optimization after training.  
- **pc_type** : *{'factorized'}, default='factorized'*  
&emsp; The type of PC to use in the model. Currently, only 'factorized' is supported.  
- **imputation_method** : *{'expectation', 'optimization'}, default='expectation'*  
&emsp; The imputation method to use during inferece.  
&emsp; - 'expectation' : Imputes values by maximizing the expected values. Faster method.  
&emsp; - 'optimization' : Imputes values by finding the optimal values using an optimizer. More accurate method.  
- **ordinal_features** : *dict or None, default=None*  
&emsp; A dictionary containing information on which features have ordinal data and how the values are ordered.  
- **max_depth** : *int, default=5*  
&emsp; Maximum depth of the PC, if applicable. Currently not used.  
- **custom_net** : *nn.Sequential or None, default=None*  
&emsp; A custom neural network to use in the model.  
- **hidden_layers** : *int, default=4*  
&emsp; The number of hidden layers to use in the neural network. Only used if **custom_net**=None.  
- **neurons_per_layer** : *int or list of ints, default=512*  
&emsp; The number of neurons in each layer in the neural network. Only used if **custom_net**=None.  
- **activation** : *{'ReLU', 'LeakyReLU', 'Tanh', 'Sigmoid', 'Identity'}, default='LeakyReLU'*  
&emsp; The activation function to use in the neural network. Only used if **custom_net**=None.  
- **batch_norm** : *bool, default=True*  
&emsp; Whether to use batch normalization in the neural network. Only used if **custom_net**=None. 
- **dropout_rate** : *float, default=0.1*  
&emsp; The dropout rate to use in the neural network. Only used if **custom_net**=None.   
- **skip_layers** : *bool, default=True*  
&emsp; Whether to use skip layers in the neural network.  
- **max_iter** : *int, default=100*  
&emsp; Maximum number of iteration to perform during training.  
- **batch_size_train** : *int or None, default=1024*  
&emsp; The batch size to use for training. If None, the entire dataset is used.  
- **batch_size_impute** : *int or None, default=256*  
&emsp; The batch size to use for imputing. If None, the entire dataset is used.  
- **tol** : *float, default=1e-4*  
&emsp; Tolerance for the convergence criterion.  
- **patience** : *int, default=10*  
&emsp; Number of iterations to wait if no improvement and then stop the training.  
- **lr** : *float, default=0.001*  
&emsp; The learning rate for the optimizer.  
- **weight_decay** : *flaot, default=0.01*  
&emsp; The weight decay (L2 penalty) for the optimizer.  
- **use_gpu** : *bool, default=True*  
&emsp; Whether to use GPU for training and imputation if available. If False, CPU is used.  
- **random_state** : *int, RandomState instance or None, default=None*  
&emsp; Random seed for reproducibility.  
- **verbose** : *int, default=0*  
&emsp; Verbosity level, controls debug messages.  
- **copy** : *bool, default=True*  
&emsp; Whether to copy the input data or modify it in place.  
- **keep_empty_features** : *bool, default=False*  
&emsp; Whether to keep features that only have missing values in the imputed dataset.


### Attributes:

- **is_fitted_**: *bool*  
&emsp; Whether the model is fitted.  
- **n_features_in_**: *int*  
&emsp; The number of features in the input data.  
- **feature_names_in_**: *list of str*  
&emsp; Names of the input features.  
- **input_dimension**: *int*  
&emsp; The number of features in the input data after pre-processing.  
- **log_likelihood_**: *float*  
&emsp; Log-likelihood of the data under the model.  
- **training_likelihoods_**: *list of floats*  
&emsp; List of recorded log-likelihoods during training.  
- **imputing_likelihoods_**: *list of floats*  
&emsp; List of recorded log-likelihoods during imputation.  
- **mean_**: *list of floats*  
&emsp; The mean values for each feature observed during training.  
- **std_**: *list of floats*  
&emsp; The standard deviations for each feature observed during training.  
- **binary_info_**: *list*  
&emsp; The information about binary features observed during training.  
- **integer_info_**: *list*  
&emsp; The information about integer features observed during training.  
- **categorical_info_**: *list*  
&emsp; The information about categorical features observed during training.  
- **random_state_**: *RandomState instance*  
&emsp; RandomState that is generated from a seed or a random number generator.


### References:

[Alvara Correia, Gennaro Gala, Erik Quaeghebeur, Cassio de Campos and Robert Peharz, (2023). Continuous Mixtures of Tractable Probabilistic Models. Proceedings of the AAAI Conference on Artificial Intelligence, Vol. 37, No. 6, Pages 7244-7252.](https://arxiv.org/abs/2209.10584) 


### Basic Example:

```python
>>> from cm_tpm import CMImputer
>>> import numpy as np
>>> X = [[1, 2, np.nan], [4, 5, 6], [np.nan, 8, 9]]
>>> imputer = CMImputer(random_state=0)
>>> imputer.fit_transform(X)
array([[1., 2., 3.],
       [4., 5., 6.],
       [1., 8., 9.]])
```
For more detailed examples, see [several examples](https://github.com/Hakim-Agni/cm-tpm/wiki/API-Documentation#examples) in this document.


---
# Methods

#### `fit(X, save_model_path=None, sep=',', decimal='.')` &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp;&emsp;&emsp;&emsp;&emsp;&emsp; [[source]](https://github.com/Hakim-Agni/cm-tpm/blob/master/src/cm_tpm/_cm.py#L233)  
&emsp; Fits the imputer on *X*. In other words, this functions trains a CM-TPM using training data *X*.  
<br></br>
&emsp; **Parameters**:  
&emsp; &emsp; - **X** : *array-like of shape (n_samples, n_features) or a filepath (csv, xlsx, parquet, or feather)*  
&emsp; &emsp; &emsp; Input data with 2 dimensions used to train the model.  
&emsp; &emsp; - **save_model_path** : *str or None, default=None*  
&emsp; &emsp; &emsp; File location to save the trained model. If None, the model is not saved to a file.  
&emsp; &emsp; - **sep** : *str, default=','*  
&emsp; &emsp; &emsp; Delimiter for csv files.  
&emsp; &emsp; - **decimal** : *str, default='.'*  
&emsp; &emsp; &emsp; Decimal seperator for csv files.  
<br></br>
&emsp; **Returns**:  
&emsp; &emsp; - **self** : *object*  
&emsp; &emsp; &emsp; The fitted `CMImputer` instance.  
<br></br>
&emsp; **Raises**:  
&emsp; &emsp; - **ImportError** : If one of {xlsx, parquet, feather} files is used without the required dependency.  

<br></br>
#### `transform(X, save_output_path=None, sep=',', decimal='.', return_format='auto')` &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp;&emsp;&emsp; [[source]](https://github.com/Hakim-Agni/cm-tpm/blob/master/src/cm_tpm/_cm.py#L301)  
&emsp; Imputes all missing values in the input dataset.  
<br></br>
&emsp; **Parameters**:  
&emsp; &emsp; - **X** : *array-like of shape (n_samples, n_features) or a filepath (csv, xlsx, parquet, or feather)*  
&emsp; &emsp; &emsp; Input data with 2 dimensions, the missing values in this data are imputed.  
&emsp; &emsp; - **save_output_path** : *str or None, default=None*  
&emsp; &emsp; &emsp; If a file location is provided, saves the output data to a file in that location.  
&emsp; &emsp; &emsp; If this parameter is not set and **X** is a file location, the output is saved to '**X** + _imputed'.  
&emsp; &emsp; &emsp; Otherwise, the output is not saved to a file.  
&emsp; &emsp; - **sep** : *str, default=','*  
&emsp; &emsp; &emsp; Delimiter for csv files.  
&emsp; &emsp; - **decimal** : *str, default='.'*  
&emsp; &emsp; &emsp; Decimal seperator for csv files.  
&emsp; &emsp; - **return_format** : {'auto', 'ndarray', 'dataframe'}, default='auto'  
&emsp; &emsp; &emsp; Format of the returned imputed data. 'auto' returns the same format as **X**, 'ndarray' always returns a `NumPy` array,  
&emsp; &emsp; &emsp; and 'dataframe' always returns a `pandas` dataframe.  
<br></br>
&emsp; **Returns**:  
&emsp; &emsp; - **X_imputed** : *array-like of shape (n_samples, n_features)*  
&emsp; &emsp; &emsp; The imputed dataset.  
<br></br>
&emsp; **Raises**:  
&emsp; &emsp; - **ValueError** : If the model is not fitted.  
&emsp; &emsp; - **ValueError** : If an unknown file format is provided as a save path.  
&emsp; &emsp; - **ImportError** : If one of {xlsx, parquet, feather} files is used without the required dependency.  

<br></br>
#### `fit_transform(X, save_model_path=None, save_output_path=None, sep=',', decimal='.', return_format='auto')` &emsp; [[source]](https://github.com/Hakim-Agni/cm-tpm/blob/master/src/cm_tpm/_cm.py#L435)  
&emsp; Fits the imputer and then imputes the missing values in the input data.  
<br></br>
&emsp; **Parameters**:  
&emsp; &emsp; - **X** : *array-like of shape (n_samples, n_features) or a filepath (csv, xlsx, parquet, or feather)*  
&emsp; &emsp; &emsp; Input data with 2 dimensions, the missing values in this data are imputed.  
&emsp; &emsp; - **save_model_path** : *str or None, default=None*  
&emsp; &emsp; &emsp; File location to save the trained model. If None, the model is not saved to a file.  
&emsp; &emsp; - **save_output_path** : *str or None, default=None*  
&emsp; &emsp; &emsp; If a file location is provided, saves the output data to a file in that location.  
&emsp; &emsp; &emsp; If this parameter is not set and **X** is a file location, the output is saved to '**X** + _imputed'.  
&emsp; &emsp; &emsp; Otherwise, the output is not saved to a file.  
&emsp; &emsp; - **sep** : *str, default=','*  
&emsp; &emsp; &emsp; Delimiter for csv files.  
&emsp; &emsp; - **decimal** : *str, default='.'*  
&emsp; &emsp; &emsp; Decimal seperator for csv files.  
&emsp; &emsp; - **return_format** : {'auto', 'ndarray', 'dataframe'}, default='auto'  
&emsp; &emsp; &emsp; Format of the returned imputed data. 'auto' returns the same format as **X**, 'ndarray' always returns a `NumPy` array,  
&emsp; &emsp; &emsp; and 'dataframe' always returns a `pandas` dataframe.  
<br></br>
&emsp; **Returns**:  
&emsp; &emsp; - **X_imputed** : *array-like of shape (n_samples, n_features)*  
&emsp; &emsp; &emsp; The imputed dataset.  
<br></br>
&emsp; **Raises**:  
&emsp; &emsp; - **ValueError** : If an unknown file format is provided as a save path.  
&emsp; &emsp; - **ImportError** : If one of {xlsx, parquet, feather} files is used without the required dependency.  

<br></br>
#### `save_model(path)` &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp; [[source]](https://github.com/Hakim-Agni/cm-tpm/blob/master/src/cm_tpm/_cm.py#L453)  
&emsp; Saves a trained model to a specified file location.    
<br></br>
&emsp; **Parameters**:  
&emsp; &emsp; - **path** : *str*    
&emsp; &emsp; &emsp; The file location to save the model to.   
<br></br> 
&emsp; **Returns**:  
&emsp; &emsp; - **None**  
<br></br>
&emsp; **Raises**:  
&emsp; &emsp; - **ValueError** : If the model is not fitted.  

<br></br>
#### `load_model(path)` &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp; [[source]](https://github.com/Hakim-Agni/cm-tpm/blob/master/src/cm_tpm/_cm.py#L505)  
&emsp; Loads a trained model from a specified file location. This is a class method, meaning it can be called without initializing a `CMImputer` instance, see [Examples](https://github.com/Hakim-Agni/cm-tpm/wiki/API-Documentation#examples).      
<br></br>
&emsp; **Parameters**:  
&emsp; &emsp; - **path** : *str*    
&emsp; &emsp; &emsp; The file location where the model is stored.   
<br></br> 
&emsp; **Returns**:  
&emsp; &emsp; - **CMImputer** : *object*  
&emsp; &emsp; &emsp; The loaded `CMImputer` instance.   
<br></br>
&emsp; **Raises**:  
&emsp; &emsp; - **FileNotFoundError** : If the file location does not contain model files.  

<br></br>
#### `transform_from_file(X, load_model_path, )` &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp; [[source]](https://github.com/Hakim-Agni/cm-tpm/blob/master/src/cm_tpm/_cm.py#L401)  
&emsp; Imputes all missing values in the input data using a `CMImputer` loaded from a file. This is a class method, meaning it can be called without initializing a `CMImputer` instance, see [Examples](https://github.com/Hakim-Agni/cm-tpm/wiki/API-Documentation#examples).      
<br></br>
&emsp; **Parameters**:  
&emsp; &emsp; - **X** : *array-like of shape (n_samples, n_features) or a filepath (csv, xlsx, parquet, or feather)*  
&emsp; &emsp; &emsp; Input data with 2 dimensions, the missing values in this data are imputed.  
&emsp; &emsp; - **load_model_path** : *str*    
&emsp; &emsp; &emsp; The file location where the model is stored.   
&emsp; &emsp; - **save_output_path** : *str or None, default=None*  
&emsp; &emsp; &emsp; If a file location is provided, saves the output data to a file in that location.  
&emsp; &emsp; &emsp; If this parameter is not set and **X** is a file location, the output is saved to '**X** + _imputed'.  
&emsp; &emsp; &emsp; Otherwise, the output is not saved to a file.  
&emsp; &emsp; - **sep** : *str, default=','*  
&emsp; &emsp; &emsp; Delimiter for csv files.  
&emsp; &emsp; - **decimal** : *str, default='.'*  
&emsp; &emsp; &emsp; Decimal seperator for csv files.  
&emsp; &emsp; - **return_format** : {'auto', 'ndarray', 'dataframe'}, default='auto'  
&emsp; &emsp; &emsp; Format of the returned imputed data. 'auto' returns the same format as **X**, 'ndarray' always returns a `NumPy` array,  
&emsp; &emsp; &emsp; and 'dataframe' always returns a `pandas` dataframe.  
<br></br>
&emsp; **Returns**:  
&emsp; &emsp; - **X_imputed** : *array-like of shape (n_samples, n_features)*  
&emsp; &emsp; &emsp; The imputed dataset.  
<br></br>
&emsp; **Raises**:  
&emsp; &emsp; - **ValueError** : If a model load path is not specified.  
&emsp; &emsp; - **FileNotFoundError** : If the model file location does not contain model files.  
&emsp; &emsp; - **ValueError** : If the model is not fitted.  
&emsp; &emsp; - **ValueError** : If an unknown file format is provided as a save path.  
&emsp; &emsp; - **ImportError** : If one of {xlsx, parquet, feather} files is used without the required dependency.   

<br></br>
#### `get_feature_names_out(input_features=None)` &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp; [[source]](https://github.com/Hakim-Agni/cm-tpm/blob/master/src/cm_tpm/_cm.py#L583)  
&emsp; Returns the feature names of the input data. In none exist, generates standard feature names.    
<br></br>
&emsp; **Parameters**:  
&emsp; &emsp; - **input_features** : *list of str, default=None*    
&emsp; &emsp; &emsp; List of feature names. If None, uses feature names seen during **fit()**.  
<br></br> 
&emsp; **Returns**:  
&emsp; &emsp; - **feature_names_out** : *list of str*  
&emsp; &emsp; &emsp; A list containing the output feature names.  
<br></br>
&emsp; **Raises**:  
&emsp; &emsp; - **ValueError** : If the model is not fitted.  
&emsp; &emsp; - **ValueError** : If input_features is not equal to feauture_names_in.  
&emsp; &emsp; - **ValueError** : If the length of input_features is not equal to n_features_in_.  
&emsp; &emsp; - **ValueError** : If n_features_in_ is not set.  

<br></br>
#### `get_params()` &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp; [[source]](https://github.com/Hakim-Agni/cm-tpm/blob/master/src/cm_tpm/_cm.py#L622)  
&emsp; Gets the hyperparameters for the `CMImputer`.    
<br></br>
&emsp; **Parameters**:  
&emsp; &emsp; - **None**  
<br></br> 
&emsp; **Returns**:  
&emsp; &emsp; - **params** : *dict*    
&emsp; &emsp; &emsp; Parameter names mapped to their values.  

<br></br>
#### `set_params(**params)` &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp; [[source]](https://github.com/Hakim-Agni/cm-tpm/blob/master/src/cm_tpm/_cm.py#L662)  
&emsp; Sets the parameters for the `CMImputer`.    
<br></br>
&emsp; **Parameters**:  
&emsp; &emsp; - **params** : *dict*    
&emsp; &emsp; &emsp; Parameter names mapped to their updated values.   
<br></br> 
&emsp; **Returns**:  
&emsp; &emsp; - **self** : *object*   
&emsp; &emsp; &emsp; An updated `CMImputer` instance.  
<br></br>
&emsp; **Raises**:  
&emsp; &emsp; - **ValueError** : If an invalid parameter is passed.  

<br></br>
#### `evaluate(X)` &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp; [[source]](https://github.com/Hakim-Agni/cm-tpm/blob/master/src/cm_tpm/_cm.py#L682)  
&emsp; Evaluates how well the trained model explains the input data using log-likleihood.    
<br></br>
&emsp; **Parameters**:  
&emsp; &emsp; - **X** : *array-like of shape (n_samples, n_features) or a filepath (csv, xlsx, parquet, or feather)*  
&emsp; &emsp; &emsp; Input data with 2 dimensions, the missing values in this data are imputed.   
<br></br> 
&emsp; **Returns**:  
&emsp; &emsp; - **log_likelihood** : *float*   
&emsp; &emsp; &emsp; The log-likelihood of the input data under the trained model.  
<br></br>
&emsp; **Raises**:  
&emsp; &emsp; - **ValueError** : If the model is not fitted.  

---
# Examples
