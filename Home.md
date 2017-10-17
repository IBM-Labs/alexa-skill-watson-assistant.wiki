# Short Name

Create an Alexa skill with serverless computing and any conversation

# Short Description

Integrate your Alexa skill with a serverless action and have a conversation about the weather, build your own conversation, or choose a conversation from the Bot Asset Exchange.

# Offering Type

Cognitive & Data Analytics

# Introduction

In this developer journey, we will create an Alexa skill using Watson Conversation via the Apache OpenWhisk serverless framework. Alexa is the voice service behind products like the Amazon Echo. IBM Cloud Functions (based on Apache OpenWhisk) will be used to integrate Alexa with Watson Conversation. An example conversation is included to demonstrate how to pass context between different intents. You can also use this journey to try out a conversation from the Bot Asset Exchange (BAE).

# Author

By [Niklas Heidloff](https://developer.ibm.com/code/advocates/niklas-heidloff/) and [Mark Sturdevant](https://developer.ibm.com/code/advocates/mark-sturdevant/)

# Code

* https://github.com/IBM/alexa-skill-watson-conversation

# Demo

* N/A

# Video

* https://www.youtube.com/watch?v=4cTSkX0wSV8

# Overview

In this developer journey, we will create an Alexa skill using Watson Conversation via the Apache OpenWhisk serverless framework. Alexa is the voice service behind products like the Amazon Echo. IBM Cloud Functions (based on Apache OpenWhisk) will be used to integrate Alexa with Watson Conversation.

An example conversation is included to demonstrate how to pass context between different intents. You can also use this journey to try out a conversation from the Bot Asset Exchange (BAE).

When the reader has completed this journey, they will understand how to:

* Create an OpenWhisk action in the IBM Cloud Functions serverless platform
* Use Redis to store a session's conversation context across events
* Import a conversation from the Bot Asset Exchange (BAE) or a JSON file
* Invoke a conversation with Watson using Node.js
* Create an Alexa skill to reach tens of millions of customers

# Flow

![](https://github.com/IBM/alexa-skill-watson-conversation/blob/master/doc/source/images/architecture.png)

1. User says "Alexa, ask Watson...".
2. Alexa invokes IBM Cloud Functions with input text.
3. The action gets the conversation context from Redis (if any).
4. The action gets a response from Watson Conversation.
5. Use the Weather Channel Data service to lookup locations and forecasts.
6. The response context is stored in Redis.
7. The response text is sent back to Alexa.
8. Alexa replies to the user.

# Included components

* [Watson Conversation](https://www.ibm.com/watson/developercloud/conversation.html): Create a chatbot with a program that conducts a conversation via auditory or textual methods.
* [OpenWhisk](https://console.ng.bluemix.net/openwhisk): Execute code on demand in a highly scalable, serverless environment.
* [Redis](https://redis.io/): An open-source, in-memory data structure store, used as a database, cache and message broker.

# Featured technologies
* [Serverless](https://www.ibm.com/cloud-computing/bluemix/openwhisk): An event-action platform that allows you to execute code in response to an event.
* [Databases](https://en.wikipedia.org/wiki/IBM_Information_Management_System#.22Full_Function.22_databases): Repository for storing and managing collections of data.
* [Node.js](https://nodejs.org/): An open-source JavaScript run-time environment for executing server-side JavaScript code.

# Blog

* https://developer.ibm.com/code/2017/10/09/create-serverless-amazon-alexa-skill-context-memory-powered-watson-conversation-weather-channel-data/

# Links
* [Watson Node.js SDK](https://github.com/watson-developer-cloud/node-sdk)
