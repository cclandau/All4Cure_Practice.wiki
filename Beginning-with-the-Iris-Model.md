Welcome to the All4Cure_Practice wiki!


Link for Installing TensorFlow on Windows: https://www.tensorflow.org/install/install_windows 

** When it says activate your TensorFlow environment (if installed with Anaconda) that just means writing the command "tensorflow" then proceed with whatever else they say



Vocabulary:
- Model: relationship between features and the label
- Training: stage in which model is gradually optimized/learned
     - supervised: examples contain labels
     - unsupervised: examples don't contain labels, finds a pattern among features
- Training Set: examples that are used to train
- Test Set: examples used to test effectiveness 
** Training Set != Test Set, otherwise you can't accurately determine model's effectiveness **
- Feature Column: data structure that tells model how to interpret data in each feature
- Neural Network: A model that, taking inspiration from the brain, is composed of layers (at least one of which is hidden) consisting of simple connected units or neurons followed by nonlinearities

![](https://www.tensorflow.org/images/simple_dnn.svg)

- Neuron: A node in a neural network, typically taking in multiple input values and generating one output value. The neuron calculates the output value by applying an activation function (nonlinear transformation) to a weighted sum of input values.
- Node: An overloaded term that means either of the following:
    - A neuron in a hidden layer.
    - An operation in a TensorFlow graph.
- Estimator class, optimizer, learning rate
    - Estimator object has train method, call data.Dataset.shuffle to shuffle the examples appropriately
![](https://www.tensorflow.org/images/tensorflow_programming_environment.png)
- Then Evaluate, Then Predict on unlabeled examples

Software: 
- Pandas: an open-sourced Python library leveraged by several TF functions
    - Pandas DataFrame table has labelled column headers and numbered rows
    - load_data function output is packed in DataFrames
- Keras: an open-sourced machine learning library
    - used tf.keras.utils.get_file function, which copies a remote csv file to a local file system

