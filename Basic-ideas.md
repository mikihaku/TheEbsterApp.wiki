## What's the essence of this project?

### Disclaimer: Since the project is very small and short, some project charter components like project budget, key stakeholders and risks were omitted.

The main purpose of this project is to **a)** learn something new and **b)** have fun.

The initial idea was to create an app that would feature some kind of hypish technology, be based on one (or more) of the services that we discussed in the class and do something useful, at least for our group.

Additionally, I wanted to give an example of a complex task that can be handled relatively easily if you put the proper set of services that can offload most difficult tasks from you.

In its final shape, the app has three main components:

* GCP based natural language processing engine _Dialogflow_ that is integrated into Google Assistant (also available of iOS).
* A webhook represented by a collection of the scripts hosted on DigitalOcean Cloud VPS (Virtual Private Server) provider
* An integration with the Canvas API and workaround to access the data from the TimeEdit

The app allows you to get information about the next class and the nearest assignment deadline by talking to the Google Assistant in a natural dialogue format. The format of this app can be used for any kind of user interaction like scheduling appointments (including doctors, hairdressers, repairs etc), making orders (eg pizza), getting information (is this book available in the library) or even manipulating physical equipment (Hey Google, make me a coffee). Business opportunities are endless :) 

On the diagram below you can see how the request is processed between user input and final verbal reply.

![App Workflow](https://cloud.google.com/dialogflow/docs/images/fulfillment-flow.svg)

If you want to get the details, have a look inside the code files. There are some comments as well.