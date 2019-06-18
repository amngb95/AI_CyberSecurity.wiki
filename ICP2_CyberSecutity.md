# ICP2_CyberSecurity

## Inference and Validation

In this Notebook we do the prediction using trained DNN Model and Perform Validation.In validation calculate the accuracy

* Downloading the Train and Test set

![](https://github.com/amngb95/AI_CyberSecurity/blob/master/ICPS/Documents/Dataset.PNG)

* Calculate loss and perform back Propogation

![](https://github.com/amngb95/AI_CyberSecurity/blob/master/ICPS/Documents/Model1.PNG)

## Epochs Output

![](https://github.com/amngb95/AI_CyberSecurity/blob/master/ICPS/Documents/DopoutEpochs.PNG)

# Dropout

* Droupout is used to reduce the overfitting of the model to the train set which impacts the model’s performance on the test/validation set.

![](https://github.com/amngb95/AI_CyberSecurity/blob/master/ICPS/Documents/DropOut.PNG)

* Calculating the Test Loss,Training loss and Accuracy for the model after adding DropOut to model

![](https://github.com/amngb95/AI_CyberSecurity/blob/master/ICPS/Documents/DropoutModel.PNG)

## Epochs Output

![](https://github.com/amngb95/AI_CyberSecurity/blob/master/ICPS/Documents/epochs_Output.PNG)

# Saving and Loading Models

* Download the train and test dataset(MNIST_Fashion Dataset)

![](https://github.com/amngb95/AI_CyberSecurity/blob/master/ICPS/Documents/saveNotebook.PNG)

![](https://github.com/amngb95/AI_CyberSecurity/blob/master/ICPS/Documents/Image.PNG)

* Create the fully-Connected network using fc_model.Network and train the network using command fc_model.train and the network is below

![](https://github.com/amngb95/AI_CyberSecurity/blob/master/ICPS/Documents/TrainingNetwork.PNG)

![](https://github.com/amngb95/AI_CyberSecurity/blob/master/ICPS/Documents/Model.PNG)

# Loading Image Data

* Load the Imagedata into google drive and pass to dataloader.Dataloader returns the batch of images and corresponding labels

![](https://github.com/amngb95/AI_CyberSecurity/blob/master/ICPS/Documents/DataTransforms.PNG)

![](https://github.com/amngb95/AI_CyberSecurity/blob/master/ICPS/Documents/TestLoader.PNG)



