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
<img width="151" alt="image" src="https://user-images.githubusercontent.com/113065946/194675381-57089e1b-048a-4d88-bd83-eaded5c7f277.png">


* **Error Response**

> * `analyze_text_sentiment('....')`
> * **Output:**  
<img width="144" alt="image" src="https://user-images.githubusercontent.com/113065946/194675396-7a3965a4-d44a-498b-a752-8e1239827cc8.png">

## Entity Analysis

***

Entity Analysis inspects the given information for entities by searching for proper nouns such as public figures, landmarks, etc., and returns information about those entities.

* **Data Parameters**  

String  

* **Successful Response**  
> * `analyze_text_entities('Picasso was an abstract painter, some of his work are in the Museum of Modern Art in New York')
`
> * **Output:**   
<img width="584" alt="image" src="https://user-images.githubusercontent.com/113065946/194675360-1f07693e-f8fa-4884-a75a-f110791ac072.png">

* **Error Response**
> * `analyze_text_entities('....')`
> * **Output:** None


## Syntax Analysis

***

Syntactic Analysis extracts linguistic information, breaking up the given text into a series of sentences and tokens (generally, word boundaries), providing further analysis on those tokens.

* **Data Parameters**  

String  

* **Successful Response**  

> * `analyze_text_syntax('Picasso was an abstract painter')`

> * **Output:**  
<img width="163" alt="image" src="https://user-images.githubusercontent.com/113065946/194675608-44dda7b0-ceb0-42cf-8765-75e4bd27e545.png">

* **Error Response**
> * `analyze_text_syntax('我 Good morning')`
> * **Output:**  
<img width="155" alt="image" src="https://user-images.githubusercontent.com/113065946/194675743-7df597c2-3a3c-406e-b2fc-6719eb40525b.png">

## Content Classification

***

Content Classification analyzes a document and returns a list of content categories that apply to the text found in the document.

* **Data Parameters**  

String  

* **Successful Response**  
> * `classify_text('ARKit combines device motion tracking, camera scene capture, advanced scene processing, and display'
            ' conveniences to simplify the task of building an AR experience. You can create many kinds of AR '
            'experiences with these technologies using the front or rear camera of an iOS device.')
`
> * **Output:**  
<img width="612" alt="image" src="https://user-images.githubusercontent.com/113065946/194675827-08ee27b9-0718-4271-a55c-dc25a3c66cda.png">

* **Error Response**
> * `classify_text('西游记是一个古代传说 but no one can proofs that it does not exist')`
> * **Output:**  
<img width="934" alt="image" src="https://user-images.githubusercontent.com/113065946/194675907-8dd9c965-37aa-473d-9f4c-d8952d89e193.png">

