# Metadata storage API 
In order for certain analytics methods to perform, a training phase needs first to occur. During training, training data are used in order to build a model describing the data, with respect to the desired analytics task. This model can later be used to analyse new data. As an example, in order to classify an input record as being an outlier or not, a certain threshold may be needed beforehand, so that the record values can be compared with it and the decision be made. This threshold is computed by a previous training phase, where a set of records is provided, along with their characterization as outliers or not.

The purpose of the analytics metadata storage is to store such thresholds, models, weights, features, etc. which are produced during training the various analytics methods available. Training processes usually involve large volumes of training data, and are usually timeconsuming. Storing the produced models allows the analytics methods to quickly retrieve
them when needed.

The following table summarizes the web service information needed to access the analytics metadata storage sub-services.

| Attribute | Value |
| -------- | -------- |
| Base URL     | /metadataStorage     |
| Method     | POST     |
| Headers      | Content-Type: application/json     |
| Sub-services |  /createModel  	<br /> /getModel <br /> /editModel <br /> /deleteModel |

