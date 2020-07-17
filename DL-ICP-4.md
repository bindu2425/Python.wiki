## 1. Follow the instruction below and then report how the performance changed.(apply all at once)
* Convolutional input layer, 32 feature maps with a size of 3×3 and a rectifier activation function.
* Dropout layer at 20%.Convolutional layer, 32 feature maps with a size of 3×3 and a rectifier activation function.
* Max Pool layer with size 2×2.Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.
* Dropout layer at 20%.Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.
* Max Pool layer with size 2×2.
* Convolutional layer, 128feature maps with a size of 3×3 and a rectifier activation function.
* Dropout layer at 20%.Convolutional layer,128 feature maps with a size of 3×3 and a rectifier activation function.
* Max Pool layer with size 2×2.Flatten layer.Dropout layer at 20%.
* Fully connected layer with 1024units and a rectifier activation function.
* Dropout layerat 20%.Fully connected layer with 512units and a rectifier activation function.
* Dropoutlayer at 20%.Fully connected output layer with 10 units and a Softmax activation function
### Did the performance change?
![](https://user-images.githubusercontent.com/66789332/87737636-1db0a780-c7a1-11ea-968a-52fe1fc003ef.png)
## 2. predict the first 4 image of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not?
![](https://user-images.githubusercontent.com/66789332/87737638-1db0a780-c7a1-11ea-8a1c-0bd13259116f.png)
## 3.Visualize Loss and Accuracy using the history object.
![](https://user-images.githubusercontent.com/66789332/87737640-1e493e00-c7a1-11ea-9496-380f55745f83.png)
* Bonus Question
## Program the question 2 using the saved model (.h5 model)
![](https://user-images.githubusercontent.com/66789332/87737635-1d181100-c7a1-11ea-81ca-9db2f5571173.png)



