# Name: Sravani Konujula
# Student id- 16230172

## Lab Assignment-3
## Objective:
### The purpose of this assignment is 
#### o	Making a prediction on the dataset using LDA
#### o	Applying Linear and RBF kernel on SVM
#### o	Applying Lemmatization and bigram on text 
#### o	Finding the results of K nearest neighbors with K values.

## Features:
#### o	Graph has been displayed for the considered dataset using LDA implementation with accuracy score
#### o	Using SVM implementation with the scikit-learn and applying SVC with linear kernel and RBF kernel
#### o	By using Lemmatization and bigram frequency on words to display top 5 words
And concatenate the sentences with high frequency words
#### o	To display the results of k nearest neighbor algorithm for k=1 and k=50 values with different accuracy score


## Configuration:
### Pycharm
### Python: 2.7.13

## Output Screens
## Task1
### Linear Discriminant Analysis and its Accuracy score with plotting it in graph.
### LDA
#### Input
[[https://github.com/sravanikonujula/Python/blob/master/Lab-3/Documentation/LDA.PNG]]
#### Output
[[https://github.com/sravanikonujula/Python/blob/master/Lab-3/Documentation/LDA-out.PNG]]
#### Scattered plot for LDA.
[[https://github.com/sravanikonujula/Python/blob/master/Lab-3/Documentation/LDA-plot.PNG]]
### Logistic reggression and its Accuracy score
#### Input
[[https://github.com/sravanikonujula/Python/blob/master/Lab-3/Documentation/LR.PNG]]
#### Output
[[https://github.com/sravanikonujula/Python/blob/master/Lab-3/Documentation/LR-out.PNG]]
### Code Snippet for Task1
### LDA source code
import matplotlib.pyplot as plt
from sklearn.model_selection import train_test_split
from sklearn.discriminant_analysis import LinearDiscriminantAnalysis
from sklearn.metrics import accuracy_score
from sklearn import datasets, metrics
from sklearn.linear_model import LogisticRegression
#load dataset
irisDS= datasets.load_iris()
info = irisDS.data
tag = irisDS.target
info_train, info_test, tag_train, tag_test=train_test_split(info, tag, test_size=0.2, random_state=36)
#LDA
design = LinearDiscriminantAnalysis()
#fitting data
Q=design.fit(info_train, tag_train).transform(info)
targ_nams = irisDS.target_names
#predicting data
y_predLDA=design.predict(info_test)
#accuracy
A=metrics.accuracy_score(y_predLDA, tag_test)
print(" \n Required accuracy score is: ", A)

plt.figure()
colours = ['orange', 'pink', 'violet']
for colour, k, targ_nam in zip(colours, [0, 1, 2], targ_nams):
    plt.scatter(Q[tag == k, 0], Q[tag == k, 1], alpha=.8, color=colour,
                label=targ_nam)
plt.legend(loc='best', shadow=False, scatterpoints=1)
plt.title('LDA for the choosen IRIS dataset')
plt.show()

### LR code:
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score
from sklearn import datasets, metrics
from sklearn.linear_model import LogisticRegression
#loading dataset
irisDS= datasets.load_iris()
info = irisDS.data
tag = irisDS.target
info_train, info_test, tag_train, tag_test=train_test_split(info, tag, test_size=0.2, random_state=36)
design = LogisticRegression()
#fitting data
Q=design.fit(info_train, tag_train)
targ_nams = irisDS.target_names
#predicting data
y_predLDA=design.predict(info_test)
#accuracy
LR=metrics.accuracy_score(y_predLDA, tag_test)
print(" \n Required accuracy score is: ", LR)

### Report
##### LDA in which more than 2 classes are taken where accuracy value is more compared to LR in which only 2 classes is taken.


## Task2
#### Input
[[https://github.com/sravanikonujula/Python/blob/master/Lab-3/Documentation/SVM.PNG]]
#### Output
[[https://github.com/sravanikonujula/Python/blob/master/Lab-3/Documentation/SVM-output.PNG]]
### Report
#### Obtained accuracies for both linear and RBF(non linear) kernels is 0.977777777 and 0.45277777778 respectively. It is mostly based on the features if linear is having high then it is preferred comparative to RBF and vice versa. In my view Linear is having high so considered linear is best.
### Code Snippet for Task2
from sklearn import datasets, metrics
from sklearn.cross_validation import train_test_split
from sklearn import svm
from sklearn.datasets import load_digits
C = 1.0
#loading datasets with digits information
D=load_digits()
Info=D.data
tag=D.target
info_train, info_test, tag_train, tag_test=train_test_split(Info, tag, test_size=0.2)
#linear
design = svm.SVC(kernel='linear')
design.fit(info_train, tag_train)
#prediction for linear
tag_predlinear=design.predict(info_test)
#linear kernal with accuracy
L=str(metrics.accuracy_score(tag_test, tag_predlinear))
print("Required Accuracy for linear kernel of SVC " + L)
#RBF
design = svm.SVC(kernel='rbf')
design.fit(info_train, tag_train)
#predction function for rbf
tag_predrbf=design.predict(info_test)
#accuracy for rbf
R=str(metrics.accuracy_score(tag_test, tag_predrbf))
print("Required accuracy rbf kernel for SVC " + R)


## Task3
### Using Natural Language toolkit worked out on the tasks lemmatization, bigram, frequency for the bigram words and top five bigram words from them and also extracting sentences in which top five words are and concatenating them.
#### Input
[[https://github.com/sravanikonujula/Python/blob/master/Lab-3/Documentation/nltk1.PNG]]
[[https://github.com/sravanikonujula/Python/blob/master/Lab-3/Documentation/nltk2.PNG]]
#### Output
[[https://github.com/sravanikonujula/Python/blob/master/Lab-3/Documentation/nltk-output.PNG]]
#### Lemmatization Input
[[https://github.com/sravanikonujula/Python/blob/master/Lab-3/Documentation/Lemm.PNG]]
#### Output
[[https://github.com/sravanikonujula/Python/blob/master/Lab-3/Documentation/Lemm_out.PNG]]
#### Bigram Input
[[https://github.com/sravanikonujula/Python/blob/master/Lab-3/Documentation/BG.PNG]]
#### Output
[[https://github.com/sravanikonujula/Python/blob/master/Lab-3/Documentation/BG-Out.PNG]]
#### top 5 Input
[[https://github.com/sravanikonujula/Python/blob/master/Lab-3/Documentation/Freq_word.PNG]]
#### Output
[[https://github.com/sravanikonujula/Python/blob/master/Lab-3/Documentation/freq%20word%20out.PNG]]
#### Extracting sentence Input
[[https://github.com/sravanikonujula/Python/blob/master/Lab-3/Documentation/sentence-conc.PNG]]
#### Output
[[https://github.com/sravanikonujula/Python/blob/master/Lab-3/Documentation/sentence-conc%20output.PNG]]
### Code Snippet for Task3
import nltk
nltk.download()
from nltk.tokenize import word_tokenize, sent_tokenize
from nltk.stem import WordNetLemmatizer
from nltk import FreqDist
from nltk import ngrams

#read the sample document
Doc = open('sample', 'r', encoding="utf-8")
txt = Doc.read();
lemma = nltk.WordNetLemmatizer()
wrds = word_tokenize(txt)
sents=sent_tokenize(txt)

#lemmatization
print("\n After Lemmatization the result is")
le = []
for word in wrds:
  L=lemma.lemmatize(word, pos='v')
  le.append(L)
print(le)

#BI-gram
print("\n Required Bigram are : \n")
wrds = word_tokenize(txt)
bi=[]
#give the esult with 2 words for the text
X = ngrams(wrds, 2)
for a in X:
    bi.append(a)
print(bi)

#frequent words finding
print("\n Required Freq in a Bigram are : \n")
freqD = nltk.FreqDist(bi)
rep_words = freqD.most_common()
#extracting top 5 words
top5_rep = freqD.most_common(5)
print(rep_words)
print("\n Required Top 5 Freq in a Bigram are : \n")
print(top5_rep)

#extracting the sentence with top 5 bigrams.
sentc_1 = sent_tokenize(txt)
rept_sentc1 = []
for senti1 in sentc_1:
    for word, wrds in bi:
        for ((p,q), l) in top5_rep:
            if (word, wrds == p,q):
                rept_sentc1.append(senti1)  # concatenation the sentenses.
print ("\n Sentences with top 5 Bigrams after concatenation are: ")
print(max(rept_sentc1, key=len))

## Task4
### KNN with accuracy score and variation between K values for 1 and 50.
#### Input
[[https://github.com/sravanikonujula/Python/blob/master/Lab-3/Documentation/KNNcode.PNG]]
#### Output for K=1
[[https://github.com/sravanikonujula/Python/blob/master/Lab-3/Documentation/k%3D1%20output.PNG]]
#### Output for K=50
[[https://github.com/sravanikonujula/Python/blob/master/Lab-3/Documentation/k%3D50%20output.PNG]]
### Code Snippet for Task4
from sklearn.neighbors import KNeighborsClassifier
from sklearn import datasets, metrics
from sklearn.model_selection import train_test_split
import matplotlib.pyplot as plt
#Load dataset
ID=datasets.load_iris()
info=ID.data
tag=ID.target
#trained and test data
info_train, info_test, tag_train, tag_test=train_test_split(info, tag, test_size=0.2)
#KNN function
design= KNeighborsClassifier(n_neighbors=1)
design.fit(info_train, tag_train)
#predict function
y_predKNN=design.predict(info_test)
#Accuracy
print("Accuracy for the required KNN is : ", metrics.accuracy_score(tag_test, y_predKNN))
kn1_range1=range(1, 50)
ss1=[]
for q in kn1_range1:
    KNN1=KNeighborsClassifier(n_neighbors=q)
    KNN1.fit(info_train, tag_train)
    y_predKNN=KNN1.predict(info_test)
    ss1.append(metrics.accuracy_score(tag_test, y_predKNN))
#ploting in graph
plt.plot(kn1_range1, ss1)
plt.xlabel("K values")
plt.ylabel("Accuracy")
plt.show()

### Report
#### o	When we taken n_neighbors=1 the accuracy score value is more comparing to n_neighbors=50
#### o	From the result my observation is accuracy score score are inversely proportional as shown in above output screens

### Deployment:
Code is written in python and we used pycharm to run this and printed result in the python console.

### Limitations:
No limitations for code snippets.
