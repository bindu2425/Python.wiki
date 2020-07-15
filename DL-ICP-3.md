## 1.In the code provided, https://umkc.box.com/s/3so2s3dx7cjp4hwnurjx6t3it161ptey, there are three mistake which stop the code to get run successfully; 
### find those mistakes and explain why they need to be corrected to be able to get the code run?
![](https://user-images.githubusercontent.com/66789332/87506603-5762a080-c631-11ea-9f6a-67adc94301c3.png)
![](https://user-images.githubusercontent.com/66789332/87506604-57fb3700-c631-11ea-9dc3-cba6f1635a01.png)
## 2.Add embedding layer to the model, did you experience any improvement?
![](https://user-images.githubusercontent.com/66789332/87506599-56317380-c631-11ea-9914-7726801e38b1.png)
![](https://user-images.githubusercontent.com/66789332/87506600-56ca0a00-c631-11ea-8425-423af76a7851.png)
## 3.Apply the codeon 20_newsgroup data set we worked in the previous classes
 * fromsklearn.datasets importfetch_20newsgroups
   newsgroups_train =fetch_20newsgroups(subset='train', shuffle=True, categories=categories,)
![](https://user-images.githubusercontent.com/66789332/87506601-56ca0a00-c631-11ea-8e2b-12912a31069c.png)
**Bonus question
* 1.Plot the loss and accuracy using history object
* 2.Predict over one sample of data and check what will be the prediction for that
![](https://user-images.githubusercontent.com/66789332/87506602-5762a080-c631-11ea-89a1-3b98557ee4a6.png)