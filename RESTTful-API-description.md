# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

In this Chapter you must describe JUST the RESTful API, NOT THE CLIENT. Remember that client and Web API should be totally decoupled.

<h3>Chapter GOALS:</h3>
<ol>
<li> Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API will be used in the project</li>
</ol>
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 7.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 7.5 points after completing this Chapter. More detailed evaluation is provided after each heading.
</bloquote>

</details>

---

# RESTful API description
## Overview
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the Web API briefly and comment which is the main functionality that it exposes to clients. Focus in the Web API not in the application which is using this API. Take into account that in the end, a WEB API is an encapsualted functionality as well as the interface to access that functionality. This section CANNOT include a description of an application or client that uses the API.  

Justify also why you want to implement this API. Comment why a developer would like to integrate this API into their application. Try to "sell" the API to your potential customers.

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] Clients using this service may implement applications similar to [...]“</em>

----



----

Remember: The general description IS NOT just a description of the functionality. Try to market your API to potential customers.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.75 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>1.75 points in this section</strong>
<ul>
<li>The description is clearly written and explains what the API is for: <strong>0.5</strong></li>
<li>The description includes a clear justification of why this project is useful. Why do you want to build this API:</li> <strong>0.5</strong>
<li>The description describes an API - not an application or client: <strong>0.75</strong>
<ul>
<li>This means that the description is written in terms of the functionality it makes available for clients, and internal working of the API</li>
<li> <em>tip</em>: don't think about human users when writing the description - think about machines </li>
</ul>
</li>
</ul>
</bloquote>

</details>

---

:pencil2: *Write here your description*

The Calorie Tracker Web API provides simple and powerful functions to record, track and observe individuals eating habits, daily activity, and their impact on body weight. API understand food as portions consisting of macros and weight. API also provides functions to track person's activity on a general level, which in this form provides the freedom for the clients to define their own set of activities based on their desired configuration. The API is specialized in calorie tracking, with an added activity tracker to provide interesting correlations in the recorded data. In the future, this API might consume a larger database of foods for clients to search portions suitable for their needs.

The API supports individual and general use cases. Individual use cases utilize the user data and are private for the user. General use cases may share the same data for all the users of the API. For example, body weight or calorie consumption data are private but portion definitions with their macro contents can be public for all the users.

API supports person records tracked by person ID, however user management and along person details (such as email, username, name, address and other personal information is left outside of the API's domain). For a single user solution for a hobbyist programmer, we would recommend using a fixed person ID for the API calls required. 

A white label calorie tracker Web API would be beneficial for different kinds of use cases. A focus on simplicity and multipurpose offers possibilities in private and commercial use cases. A hobbyist could effortlessly write a simple tracker with her personal focus areas and use the Web API as a specialized database, with an easy deployment mechanism (e.g. Docker). An example of a corporate use case would be a senior home with calorie- and macro consumption tracking needs for taking care of the seniors. What makes the API interesting is the possibility to get relational data between a person's food consumption, person's activity, and person's weight. Approximations of the current weight gain or loss rates are also easily retrievable via this Web API.

## Main concepts and relations
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users. This section will be used in Deadline 3 to generate the list of resources. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows easily the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>1.5 points:</strong>
<ul>
<li>Concepts are named and described: <strong>0.5</strong></li>
<li>Relations among concepts is clear: <strong>0.5</strong></li>
<li>A diagram that shows relations between concepts is provided: <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: *Write here your text and draw the diagram*

<img src="diagrams/main-concepts.png"></img>

The Calorie Tracker Web API is simple and powerful functions to record, track and observe individuals’ eating habits, daily activity, and their impact on body weight. API

A portion is either a plain food ingredient such as Granny Smith Green Apple or Valio Valiojogurtti Mansikka, or composition of the previous. For example "Morning Yogurt" could be 2 parts (per weight) of Yoghourt and 1 part of a banana.

All portions have macros defined as % of weight: protein, carbs, fat, and alcohol.

The portion may have density optionally defined when appropriate. For example, plain oatmeal might be easier to measure in volume rather than in weight.

The meal is a collection of portions with a defined weight for each item. The meal can be recorded consumed meal or a predefined planned meal. The meal can also be used as a template in meal planning. A consumed or planned meal requires a person ID for reference.

Body weight is a simple record of body weight measurement with date, time and person ID.

Activity is a generalization for any activity consuming energy. The activity consists of intensity and duration, with optional additional properties. An example of an additional property: Speed.

Activity record is a realization of Activity with added duration, person ID and date and time.

Intensity is a rate of energy consumption per time spent in the Activity.

Example activity record: "Running"
 - duration: 60 minutes
 - intensity: 650 kcal (per hour)
 - optional:
        speed: 7:00 km/min
 - personId: 12345

Report(s) are summaries and aggregations of interesting data collected over a given period.

All units used in the API are SI metrics. (cal, grams, meters, liters)



## API uses
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least two clients that could use your Web API. You must explain here which is the functionality provided by the client, and how use the Web API to implement this functionality.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.75 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>1.75 points</strong>
<ul>
<li>The client descriptions are written clearly and explain what they are for: <strong>0.75</strong></li>
<li>Descriptions outline what parts of the API each client uses, and how: <strong>0.5</strong></li>
<li>At least two more examples of clients are provided (1-2 sentences per client):<strong>0.5</strong></li>
</ul>

</bloquote>

</details>

---



:pencil2: *Write here your text*

Weight tracker API clients:

<strong>Client 1: Fitness/weight loss app:</strong>

The functionalities include:

<li>User profiles: Creating user profiles with measurements: height, weight, age, sex, weight goals, activity level. (client, cookie or another API for user management)
<li>Personalized weight loss/gain plan for the user according to their stats. (client built in + records retrieved through the API)
<li>Calculating the estimated time until weight goal is reached, and recommended average calorie intake per day. (client built in)
<li>Users are able to record and store their weight progress. (via the API)

Food diary:

<li>Recording foods with quantities, calories and macros, and saving them in the database. (via the API)
<li>Retrieving entries from the database, and combining them to create recipes. (via the API)
<li>Meal planning. (via the API)

Activity diary:

<li>Recording sports or activities and related calorie consumption. (via the API)
<li>Choosing the intensity level. (built in client, or individual activities over the API)
<li>Dashboard. ( client built-in presentation, according to the data retrieved through the API)
<li>Provides statistics and graphs related to weight progression over time, calorie consumption and macros consumed over time, plots relationship between weight and calorie/macro amounts. (via the API)

The client retrieves the data based on the person ID and makes predictions of estimated time until the weight goal is reached (client built-in), according to stats (API). Each time weight is recorded, estimated time and recommended daily calorie intake are recalculated, and graphs are updated to include the latest entries.

The food data and activity data becomes globally available to all users, unless the user chooses the option “private”. In that case, the entry will be available only to that specific user. (thorough the API)


<strong>Client 2: Health/activity monitoring app (for elderly home)</strong>

Functionalities:

<li>Healthcare personnel profiles with authentication. (profiles and authentication left for client implementation)
<li>Creating patient profiles with measurements. (client implementation)
<li>Setting activity goals or weight goals for patients.is (client implementation)
<li>Users are able to record and store their patient’s weight/activity levels. (via the API)
<li>Similar functionalities as the weight loss app, but the authenticated user (aka healthcare personnel) is able to visualize, record, and set plans for a number of patients.

<strong>Client 3: Population nutrition and activity analysis</strong>

Client is able to retrieve food and activity data and compute population summaries and visualizations for analysis. For example: Studying the activity level in different age groups, Compare protein intake male vs female, etc.
 * Food and activity records can be fetched through the API based on person ID.
   -- person management along person details requires integration against another API supporting ID based person identification.

## Related work
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>2.5 points</strong> in this secton:
<ul>
<li>The selected API is similar or related to the project topic: <strong>0.5</strong></li>
<li>The API classified correctly, and is described in terms of offered functionality: <strong>1.0</strong></li>
<li>An example of a client that uses this API is provided, explaining briefly what it does: <strong>0.5</strong></li>
<li>An additional API is provided <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: *Write here your text*

The FatSecret platform REST API is a food database that contains detailed food information with nutrition values. FatSecret provides a REST and a Javascript API without Hypermedia support: https://platform.fatsecret.com/api .  It allows developers to integrate detailed information about various foods into websites and apps. It contains food info such as macros, vitamins and minerals, calcium, sugars etc.
An example of a client that uses the Fatsecret API, besides many weight loss/nutrition trackers similar to the one in this project, is the Menumatch game that provides the user with a nutrition label and a choice of two foods, and asks which one the label belongs to.

USDA FoodData Central API https://fdc.nal.usda.gov/api-guide.html

U.S. Government managed API for food ingredient database. Traditional REST API, without Hypermedia support. A convenient Open API v3 specification is provided.


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Topic    |    Oana    |       0,5 h      |
|Topic    |    Juha    |       1,75 h     |
|Requirements| Oana    |       3 h        |
|Requirements| Juha    |       2 h        |
|PM       |    Oana    |       3,25 h     |
|PM       |    Phong   |       1 h        |
|PM       |    Juha    |       3,25 h     |
|Api Desc |    Oana    |       3 h        |
|Api Desc |    Juha    |       5 h        |
