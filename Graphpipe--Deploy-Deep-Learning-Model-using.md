
Over the past few years, there is a pretty progress in machine learning. Todays, you can grab one of handful frameworks like **Keras**, **Tensorflow** and **pyTourch** to generate machine learning model within hours.

But, the problem is there are many challenges to deploy the trained model into production environment. Here, I will explore how to deploy the model with few lines of coding using GraphPipe and predominantly get rid out from headache.

There is a proven metrics post about [GraphPipe](https://blogs.oracle.com/developers/introducing-graphpipe). You can find more about it with documentation, examples here https://oracle.github.io/graphpipe

Here, I will demonstrate to deploy a trained model using keras API and segregate the deployment method into two.
1. With custom objects (like custom loss function, metrics, etc.,):
    - save the model as json
      ```
       model_json = model.to_json()
       with open(MODEL_PATH+"json_model.json", "w") as json_file:
       json_file.write(model_json)
      ``` 

    - save the model weights as .h5
      ```
      # load json and create model
      json_file = open(MODEL_PATH + 'json_model.json', 'r')
      loaded_model_json = json_file.read()
      json_file.close()
      ```

    - again save the entire model as .h5
      ```
      loaded_model  = model_from_json(loaded_model_json)
      loaded_model.load_weights(MODEL_PATH + 'weight_file.hdf5')
      ```
    - now, you can follow the https://github.com/oracle/graphpipe-tf-py/blob/master/examples/RemoteModelWithGraphPipe.ipynb to convert the keras model into tensorflow .pb graph file
    - You should do the step a to c. So, when loading the model, the all custom objects will able to load with NO error. Else will get an error message as shown below since the loss function which I used for training is custom one and it is not in the Keras utils
![Model Load Error](https://github.com/anburiyan/tutor-documentation/blob/master/load_modle_error.png)
    - There is an alternate way to mention the custom object. But, above the way is very easy and no need to declare the custom function in the production environment
https://github.com/keras-team/keras/issues/3977#issuecomment-289036668

2. With No custom objects:
    - simply save the model as .h5
    - Now, you can follow the https://github.com/oracle/graphpipe-tf-py/blob/master/examples/RemoteModelWithGraphPipe.ipynb to convert the keras model into tensorflow .pb graph file


## GraphPipe Prediction:
![GraphPipe Prediction](https://github.com/anburiyan/tutor-documentation/blob/master/graphpipe_prediction1.png)
## Normal Prediction:
![GraphPipe Prediction](https://github.com/anburiyan/tutor-documentation/blob/master/normal_prediction.png)

