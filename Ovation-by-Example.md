# Introduction

We realised that when working on NLU tasks, most of our time is invested in the data preprocessing, creating a vocabulary, pre loading your own word embeddings with pre-trained word embeddings, etc. It takes a lot of time to reach a point where you can just build your cool architecture and train a new model. With existing meta frameworks for Deep Learning like Keras, TFLearn, etc. it sometimes takes a few minutes to write the code for the model architecture. It is the data preprocessing that is a nightmare. To make your life easier and help you solve problem in **Conversational Intelligence** (CI), we developed a framework that would not just help you in building Deep Learning models for CI faster, but also provide you with templates that you can use out of the box to build and train your own model architectures. This page walks you through an example and shows how you can use the Ovation-CI framework to develop models from scratch. We will start with a very basic example of **A Tweet Emotion Classification** and then show another example in which we will train a **BLSTM Regression Model** to generate a sentiment score given a review in **German**.

# Requirements

It is recommended to complete the basic requirements mentioned in the [**How to prepare for OSA**](https://github.com/mindgarage/Ovation/wiki#how-to-prepare-for-osa) section in the [Home](https://github.com/mindgarage/Ovation/wiki) Page.

# A Tweet Emotion Classifier

Let us build a **Tweet Emotion Classifier** from scratch.