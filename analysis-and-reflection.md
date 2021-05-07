# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
In this section we are going to evaluate also the project management


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 4.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 4.5 points after completing the Analysis and Reflection section.
</bloquote>

</details>

---

# Analysis and reflection

## Future Work

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Future work is provided and carefully thought out: <strong>1.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: *Write here your text*

Oana: We designed many functionalities that ended up not being implemented, like the activity records. Either we should have narrowed the scope for this course or 
just try to implement everything :).
UI is pretty basic and doesn't cover the whole use case, it could be improved.
I don't have any other ideas for improvement, everything in this project was all new to me.

//
CLIENT
Our API was designed from the beginning to be an API for other systems to utilize. We made decisions such as not having personal details other than ID, or any authentication for the API. All this is planned to be handled by the client system. The client app, therefore, is a bit out of the context of the purpose of the API. For making the client better, authentication should be implemented first. Then a real purpose with business-focused use-cases should be defined and plan the changes for the client accordingly. ReactJS as client tech will do the job and will scale in all needs there shall be.

API
The hypermedia controls of the API are still upcoming, even we got some of them in place and also unit-tested, the full benefit from them can be utilized only when everything is in place and no hard routes are needed anymore. That would be the most important improvement for the current scope of the API.

We did implement a Docker deployment for the API. However if this would be an API to be deployed into a production environment, a lot of improvements on cloud-related attributes are needed. Monitoring, backing-up, fault tolerance, etc. are just a few things to consider before going into production. Maybe I'd focus on the mentioned things first.

## Lessons learnt

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of what was learned while working on the project <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: *Write here your text*

Oana: From the work perspective I would have reserved more time and started each task earlier,
I would have studies the RESTFUL principles to gain a better understanding before starting the project.
I would have researched some debugging strategies before starting to debug. I would have done more javascript tutorials and learn about front-end.

Everything was new. Learned what is an API, how to design it, how to document, the Flask framework, SQLalchemy, ORM, version control, etc.

//
I think it would have been beneficial to start the client implementation a bit earlier in the project. However, we were quite tied to the steps described in the DL phases so the client implementation was the last step.

Reactjs and learning of JS on the fly were overkill. We spent a lot of time choosing the frontend tech and defaulted to Reactjs due to a huge amount of online resources available. Still, we should have chosen something simple.

The only real change I'd do from the project management perspective is to try to finalize each phase even more than what we managed before the deliveries.

In the next round, I'd focus even more on the navigation of the API. The State Diagram approach worked very very well, even though it requires a lot of effort to finalize into something that can be implemented.

## Comments about the project

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of the easiest/most difficults parts of the projects <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: *Write here your text*

Oana: Easiest part was the use of python and SQLite.
Difficult was everything. Especially challenging was debugging and testing the API. 
The front-end part was a bit too much for me, as I never used Javascript or React before. Did not feel like I am able to contribute anything there.

//
Quite a lot of issues with learning Framework specific things. Such as how to set Accept-Origin headers with Flask or how to initialize SQLAlchemy DB without facing an issue of an Application not present. Reactjs was a bit of an overkill. Early in the beginning, the SQLAlchemy models were challenging and if they would not have been set in the exercises we would have skipped the ORM altogether and implement a SQL-based solution instead.

The easiest part was unit testing, as it was presented very well in the course examples.

## Comments about the course

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Useful course feedback - what we should change, what we should keep: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---

:pencil2: *Write here your text*


Oana: Exercises were very time consuming(for me at least, I don't know if they should be changed). 
The exercise content is good. 
The project is good. Everything is good.

//
The content was challenging enough to force everyone to learn something. The exercises were awesome! I loved the concept even
though some of the content was a bit manual work. Sometimes the scope of the project was quite a lot for two persons to handle as one of the team members dropped out. Maybe the workload would have been easier for a full team. I'd recommend a smaller scope to be delivered (exact limitations for min & max) and focus on the quality. Less is more. Overall in the Uni, I'd like to see more focus on the code structure and quality than the resulted features in code deliverables.

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Analysis|Juha|1.5 h| 
|Analysis|Oana|? h| 
|||| 
|||| 
|||| 
