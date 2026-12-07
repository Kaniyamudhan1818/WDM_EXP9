# EX9 Preprocessing on Twitter Data using Rapidminer
## DATE: 07-12-2026
### NAME: KANIYAMUDHAN V
### REG NO: 212224040148
### AIM: To implement preprocessing technique on Twitter Data using Rapidminer
### Description: 
<div align = "justify">
RapidMiner provides data mining and machine learning procedures including: data loading and transformation (ETL), data preprocessing and visualization, 
predictive analytics and statistical modeling, evaluation, and deployment. RapidMiner is written in the Java programming language. 
RapidMiner provides a GUI to design and execute analytical workflows. Those workflows are called “Processes” in RapidMiner and they consist of multiple “Operators”. 
Each operator performs a single task within the process, and the output of each operator forms the input of the next one. Alternatively, the engine can be called from 
other programs or used as an API. Individual functions can be called from the command line. 
RapidMiner provides learning schemes, models and algorithms and can be extended using R and Python scripts.

### Procedure:
1) ***Import Twitter data:*** Import the Twitter data into RapidMiner. You can do this by selecting the appropriate
data source operator, such as "Read Excel" or "Read CSV," and specifying the location of your Twitter data
file.
2) ***Preprocess data:*** Preprocess the imported data to clean and prepare it for text processing. Use the following
operators for preprocessing:
    <p>a. Tokenize: Split the text into individual words or tokens.
    <p>b. Transform Cases: Convert the text to lowercase or uppercase to ensure consistency.
    <p>c. Remove Stopwords: Remove common words that do not provide much meaningful information.
    <p>d. Remove Special Characters: Eliminate special characters, such as punctuation marks or symbols.
    <p>e. Remove Numbers: Exclude numeric values from the text.
3) ***Stemming:*** Apply stemming to reduce words to their root forms. You can use operators like "Stem (Porter)"
for this purpose.


### Output:

<img width="1915" height="1072" alt="image" src="https://github.com/user-attachments/assets/b36e2a1d-1a16-4425-9ec8-f1644f682398" />

<img width="1912" height="1077" alt="image" src="https://github.com/user-attachments/assets/f4e8eb0a-9625-4f04-951c-6ae4b516e873" />

<img width="1915" height="992" alt="image" src="https://github.com/user-attachments/assets/0f9afdd2-7230-4f55-adf6-72ef8574ed80" />

<img width="1442" height="1075" alt="image" src="https://github.com/user-attachments/assets/4177689c-fb5a-4eab-ba46-a457226402ae" />

### Result:
Thus, the preprocessing of Twitter data was successfully implemented using RapidMiner. The raw Twitter data was cleaned and transformed through tokenization, case transformation, token filtering, stopword removal, and stemming. The processed data was obtained successfully for further text mining and analysis.
