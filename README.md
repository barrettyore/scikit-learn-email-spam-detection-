# email-spam-detection-

#data set
dataset is from kaggle and avalible here: https://www.kaggle.com/datasets/somesh24/spambase
the csv file is also avalible in the files
#code 
programmed in python with google colab avalible to download in the files as well as here
https://colab.research.google.com/drive/1ziKfeKRh2_SL2agvFNTUYfhk_eynigs1?usp=sharing

#about the dataset
The dataset, according to the Kaggle page, was compiled from a collection of personal emails and actual spam examples. It consists of the frequency of certain words appearing in emails, along with a class variable serving as our target.

Since the non-spam emails originated from a personal inbox, frequencies related to 'George,' the year '1999,' and two area codes are included, which contribute to identifying non-spam. Additionally, other word frequencies, such as 'telnet,' are likely present because George might have experience with BBS systems, indicating a more technically inclined user. While this is excellent for a personalized spam filter, I am more interested in creating a general filter. Therefore, I will drop some of these features, hoping to both reduce the number of features and make the filter more broadly applicable.

#cleaning and pre processing 



To explore and preprocess the data, I first checked for null values and duplicates. I found no null values, but around 400 duplicates out of 1,500 data points, so I opted to remove the duplicates. I then examined the columns and found that some were too personal and could lead to negative outcomes when they should be positive for the general population. The dataset’s Kaggle page mentions that the emails were collected from an actual inbox, which explains this level of personalization. As a result, I removed the features that I found to be too personal.

#model selection 
I opted to use a random forest model due to its strength with feature-heavy datasets and its robustness against overfitting.

#model evaluation 
For my first model test, I opted for 20 trees with 3 estimators each and achieved recall, F1, and precision scores above 0.90. For our use case of detecting spam emails, a high precision is especially important. Overall, the model performed well, but I wanted to test it further.

#futher testing 
To further analyze the model, I first checked a correlation matrix to see if any features were redundant. I probably should have done this earlier, but it turned out not to be an issue. I then opted to run a 30-fold cross-validation. This resulted in an average precision of 94%, with a minimum of 86%. The minimum score concerned me, so I began tuning the hyperparameters. I eventually settled on 100 trees and 5 features, which produced the same 94% average precision but improved the minimum to 88%. While there is still some tuning needed before I would confidently roll this model out, I am satisfied with the results for this assignment.


AI NOTICE some code had minor correction by AI and all paragaphs were reworded and corrected by AI 

