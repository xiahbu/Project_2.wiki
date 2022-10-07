# Google NLP
***
Natural Language Processing (NLP) research at Google focuses on algorithms that apply at scale, across languages, and across domains.

## Sentiment Analysis

***
In this section, you will perform Sentiment Analysis on a string and find out the Score and Magnitude using the Natural Language API.

The Score of the sentiment ranges between -1.0 (negative) and 1.0 (positive) and corresponds to the overall sentiment from the given information.

The Magnitude of the sentiment ranges from 0.0 to +infinity and indicates the overall strength of sentiment from the given information. The more information that is provided the higher the magnitude.

* **Data Parameters**  

String  

* **Successful Response**  

> * `analyze_text_sentiment('I am sad')`

> * **Output:**  
`text      : I am sad 
score     : -90.0%  
magnitude : 90.0%`

* **Error Response**

> * `analyze_text_sentiment('....')`
> * **Output:**  
`text      : ....
score     : 0.0%
magnitude : 0.0%`

