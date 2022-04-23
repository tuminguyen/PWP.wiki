# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

:pencil2: *Write your description here*

In this project, we develop a sport booking system called BYC. This work is based on the concept of [play.fi](https://play.fi/booking/booking-front), the sport booking platform over Finland. BYC is re-scaled to one sport center in Oulu only. The web APIs offer users different functionalities, in which, users can see all available courts and time slots to book for their chosen sport and date after logging in. Slots are displayed in grids or table with different colors for **booked** and **free** status. This API can be used for more sport centers over Finland or even the world. We can also utilize it for other booking services such as restaurant or cinema by just slightly modifying the applications.

---

## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2: *Write your text here and draw the diagram*

**Main concepts:**
- User: person who use or experience the BYC system to book courts

- Sport: sport that center offers to book 

- Court: quadrangular and playable area for each type of sport

- Reservation: a kind of booking receipt or confirmation

**Relations:**
![diagram](https://github.com/tuminguyen/PWP/blob/master/uploads/PWP-BYC-diagram.png)

The API offer users to book courts for different sports. Users can register and log in to the system with the unique username. On login, they can view and choose the sport as well as the desired date. System will then list out all the slots, including _"booked"_ and _"free"_ by using 2 different colors to easily distinguish them. 

There are several courts for one sport and each court has multiple time slots. From that, user will have many options to choose for their booking. After making the confirmation, booking will be saved to the user account reservation list, which they can check/see it later. System will also send an email to the user with the booking information, for example: _booking number_, _reservation date and time_, _username_, _court_. In the reservation list, user can delete the reserved slots whenever they want as long as they cancel the shift before 6 hours of the starting time. Also, once logged in, user can update their profile, basic information, avatar, and view their booking history.

---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least two clients or services that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

:pencil2: *Write your text here*

Describe at least two clients or services that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 

1. Booking sport shift over the world.
The API can be scaled up worldwide. From that, all centers **over the world** can offer their customers to book the courts online by using the same platform (BYC) instead of installing or accessing different websites. If centers from all the countries using BYC, users only need to follow simple steps to complete the booking for their shift. _The process is described as follows:_
- Choose country
- Choose city
- Choose sport center
- Same steps: pick sport, pick date, pick time, book and confirm

2. Booking ticket in cinema
The API can be used for the same concept of booking in cinema. By using BYC, users can check out for the tickets thereby freely customize their preferences such as time and seat, etc.,. _The process is described as follows:_
- Choose the cinema
- Choose movie
- Choose date and time
- Choose seats
- Checkout

3. Booking the doctor appointment
Hospitals (or private clinics) can utilize BYC as the system for booking appointment with doctors. This will help in scheduling appointment, which results in reducing the overloaded work and avoids crowd at the hospital. _The process (for one hospital) is described as follows:_
- Choose doctor
- Choose date
- Choose time
- Report the diagnosis
- Make a reservation

4. Booking car parking lot
There are several parking areas in a city and this API can help to reserve a parking lot from it. Also, this reduces the efforts in finding a parking place, in case users do not know the locations of the parking areas. BYC will list out the availability of parking lots from different parking locations in the city. Afterwards, users can freely choose the parking place as well as other preferences such as time and lot for their reservation. _The process (for one city) is described as follows:_
- Choose the parking place
- Choose the date
- Choose the time
- Choose the lot
- Make a reservation

## Related work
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

:pencil2: *Write your text here*

**Play.fi:**
As mentioned earlier, this work resembles play.fi, which utilizes REST APIs with HTTP protocol specifically GET and POST for different functionalities, namely signup, signin and display courts' availability, view the booking history, etc., 

Client can use the API via portal (web interface). They can interact by clicking or typing (when log in). For example, to book a court, the client need to login _(click and type)_, pick sport _(click)_, pick date _(click)_, pick time slot _(click)_ and confirm button _(click)_.

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 