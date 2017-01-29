# Introduction to Software Design and Engineering Final Project 
Welcome to the introSDE-FinalProject-REST-processCentric wiki!

Student name: Muhamad Hisyam bin Saimin

Email: muhamad.binsaimin@studenti.unitn.it

Process centric layer serve all requests coming directly from users (from application interface).<br/>

It serves as gateway to all modules which reside under it.<br/>

This layer redirect the request to the proper underlying service or a set of services.<br/>

Specifically it update the new value of goal keyed in by user by passing the value to the storage layer and called the business-logic layer and compare this value to the goal value set in Goal table of the database. <br/>

This module also call the storage layer to update goal, and get motivation quote.<br/>

The module use RESTful service.


**Deployed heroku link :**
>> https://sdeprocesscentrichisyam.herokuapp.com

## Below are the service endpoint

###1. PUT /introsde/processCentric/updateHP

This request updates the health profile value for the user with the personid=1 and compare it to the goal value set.

>> https://sdeprocesscentrichisyam.herokuapp.com/introsde/processCentric/updateHP

**Body Request Example**	
```
 { "measureName": "sleep", "value": "6" }
```

###2. PUT /introsde/processCentric/updateGoal

This request updates the value of the goal (sleep, step, water) and uses JSON.

>> https://sdeprocesscentrichisyam.herokuapp.com/introsde/processCentric/updateGoal

**Body Request Example**	
```
 { "type": "sleep", "value": 10, "idGoal": 3 }
```

###3. GET /introsde/processCentric/getQuote

Fetch random quote from Quoteondesign API and uses JSON.

>> https://sdeprocesscentrichisyam.herokuapp.com/introsde/processCentric/getQuote


**Example Response**	
```
{
  "quote": "Often design departments are viewed as little decoration groups... They'll make everything look pretty. Well, I can tell you, that doesn't work.  ",
  "author": "Peter Phillips",
  "id": 407,
  "permalink": "http://quotesondesign.com/?p=407"
}
```


###4. GET /introsde/processCentric/getQuote2

Fetch random quote from Foresmatic API and uses JSON.

>> https://sdeprocesscentrichisyam.herokuapp.com/introsde/processCentric/getQuote2

**Example Response**	
```
{
  "quoteLink": "http://forismatic.com/en/6d7cd4081d/",
  "quoteText": "Nothing ever goes away until it has taught us what we need to know.",
  "senderName": "",
  "quoteAuthor": "Pema Chodron",
  "senderLink": ""
}
```
