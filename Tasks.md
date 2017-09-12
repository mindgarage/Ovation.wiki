# Introduction

At OSA-alpha, we are aiming at solving five important tasks in Conversational Intelligence. These tasks have been developed keeping in mind their business utility and scientific contribution. The following are the tasks 

**1. A Deep Conversational Framework (Ovation-CI)**: Build a deep learning based Conversational Intelligence Framework that is actively trainable, stand-alone deployable, RESTful and easily extendable.

**2. Core Components of (Ovation-CI):** Develop the building blocks of a Conversational Intelligence framework, which are,

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**a.** **Intent Classification**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**b.** **Entity Recognition**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**c.** **Sentiment Analysis**

**3. Business Use-cases:** Develop demos for two business use-cases that will be presented at OSA-alpha using some existing open-source frameworks like [Rasa](https://rasa.ai/). 

**4. Ovation Voice:** Develop demos for the same use-cases **(as mentioned above)** using the Ovation Voice Interface.

The following sections will describe each of them in detail.

# 1. A Deep Learning based Conversational Framework (Ovation-CI)

Every chatbot is built upon a Conversational Intelligence framework that is composed of many components. These components enable the chatbot with various functionalities like **(1)** classifying the intent of what the user said **(2)** extracting the entities of in the users' statement **(3)** extracting the sentiment of the users' statement, (4) generating a response or sampling a response from a predefined set of responses, as a reply to the users' statement (query). A conversational Intelligence framework is not limited to just these components. It can have any other component that helps in making the conversation more natural with a user or extract information from what the user said. 

This framework needs to have four important features, which are,

**1. Active Learnability:** A chatbot developer should be able to develop new chat scenarios and train a new model using **Ovation-CI** whenever he/she wants.

**2. Stand-Alone Deployability:** **Ovation-CI** should be deployable as a server and used stand-alone. Ideally, its components should be modular enough to give scope for heterogeneity.

**3. RESTful:** **Ovation-CI** should be accessible by RESTful APIs. E.g., you should be able to make an API call like `http://<your-domain>/ovation?q="hello Ovation"` and get a response like 

```json
{
  "query": "hello Ovation",
  "intents": [
    {
      "intent": "greetings",
      "intent_id": 1,
      "confidence": 0.85
    },
    {
      "intent": "welcome",
      "intent_id": 2,
      "confidence": 0.15
    }
    ],
    "entities": [
        {
          "start": 6,
          "end": 12,
          "value": "Ovation",
          "entity": "organisation",
          "confidence": 0.76
        }
    ],
    "response": ["Hello, how can I help you?"]
}
```

**4. Easily Extendable:** **Ovation-CI** should be easily extendable by having scope for adding new components to its processing pipeline (described below).

The Ovation-CI architecture that we have in mind is shown in the image below. It is just for reference and not for developing something exactly like this. We want our participants to come up with innovative idea and extend the architecture mentioned below and develop it.

![Ovation-CI Architecture](https://docs.google.com/drawings/d/e/2PACX-1vQwdUwJ25uX7r2iER46u3VZIgxp53Dy9gknYljvNNEd4RgMQPF7feNrhjvP_gDwxH8roBo56Hh4cX3Y/pub?w=3826&h=1331)
