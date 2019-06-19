# Introduction to Deep Learning with PyTorch
Exercise 1 
Calculate the output of the network with input features features, weights weights, and bias bias. Similar to Numpy, PyTorch has a torch.sum() function, as well as a .sum() method on tensors, for taking sums.

![](https://github.com/amngb95/AI_CyberSecurity/blob/master/ICPS/Documents/ICP1_Pic1.PNG)

Exercise 2
Calculate the output of our little network using matrix multiplication.

![](https://github.com/amngb95/AI_CyberSecurity/blob/master/ICPS/Documents/ICP1_Pic2.PNG)

Exercise 3
Calculate the output for this multi-layer network using the weights W1 & W2, and the biases, B1 & B2.

![](https://github.com/amngb95/AI_CyberSecurity/blob/master/ICPS/Documents/ICP1_Pic3.PNG)

# Neural networks with PyTorch
Exercise 1
Flatten the batch of images images. Then build a multi-layer network with 784 input units, 256 hidden units, and 10 output units using random tensors for the weights and biases. For now, use a sigmoid activation for the hidden layer. Leave the output layer without an activation, we'll add one that gives us a probability distribution next.

![](https://github.com/amngb95/AI_CyberSecurity/blob/master/ICPS/Documents/ICP1_Pic4.PNG)

Exercise 2
Implement a function softmax that performs the softmax calculation and returns probability distributions for each example in the batch. Note that you'll need to pay attention to the shapes when doing this. If you have a tensor a with shape (64, 10) and a tensor b with shape (64,), doing a/b will give you an error because PyTorch will try to do the division across the columns (called broadcasting) but you'll get a size mismatch. The way to think about this is for each of the 64 examples, you only want to divide by one value, the sum in the denominator. So you need b to have a shape of (64, 1). This way PyTorch will divide the 10 values in each row of a by the one value in each row of b. Pay attention to how you take the sum as well. You'll need to define the dim keyword in torch.sum. Setting dim=0 takes the sum across the rows while dim=1 takes the sum across the columns.

![](https://github.com/amngb95/AI_CyberSecurity/blob/master/ICPS/Documents/ICP1_Pic5.PNG)

Exercise 3
Create a network with 784 input units, a hidden layer with 128 units and a ReLU activation, then a hidden layer with 64 units and a ReLU activation, and finally an output layer with a softmax activation as shown above. You can use a ReLU activation with the nn.ReLU module or F.relu function

![](https://github.com/amngb95/AI_CyberSecurity/blob/master/ICPS/Documents/ICP1_PIC6.PNG)

# Training Neural Networks
Exercise 1
Build a model that returns the log-softmax as the output and calculate the loss using the negative log likelihood loss. Note that for nn.LogSoftmax and F.log_softmax you'll need to set the dim keyword argument appropriately. dim=0 calculates softmax across the rows, so each column sums to 1, while dim=1 calculates across the columns so each row sums to 1. Think about what you want the output to be and choose dim appropriately.

![](https://github.com/amngb95/AI_CyberSecurity/blob/master/ICPS/Documents/ICP1_PIC7.PNG)

Exercise 2
Implement the training pass for our network. If you implemented it correctly, you should see the training loss drop with each epoch.

![](https://github.com/amngb95/AI_CyberSecurity/blob/master/ICPS/Documents/ICP1_Pic8.PNG)

# Video Link

[ICP1_Video](https://www.youtube.com/watch?v=0WuQn-5LGQQ&feature=youtu.be)
