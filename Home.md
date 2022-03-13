# BYC - Book Your Court

Book Your Court _(abbreviated as BYC)_ is a sport booking system, created by two master students of University of Oulu, [Huong Nguyen](https://tuminguyen.github.io/hmnguyen.github.io/index.html) and Vandana Yadav. By using BYC, users can easily book or take a reservation for courts for their training shift online.

## Overview
In this project, we develop a sport booking system called BYC. This work is based on the concept of [play.fi](https://play.fi/booking/booking-front), the sport booking platform over Finland. BYC is re-scaled to one sport center in Oulu only. The web APIs offer users different functionalities, in which, users can see all available courts and time slots to book for their chosen sport and date after logging in. Slots are displayed in grids or table with different colors for **booked** and **free** status. This API can be used for more sport centers over Finland or even the world. We can also utilize it for other booking services such as restaurant or cinema by just slightly modifying the applications.

## Main concepts and relations
**Main concepts:**
- User: person who use or experience the BYC system to book courts

- Sport: sport that center offers to book 

- Court: quadrangular and playable area for each type of sport

- Reservation: a kind of booking receipt or confirmation

**Relations:**
![diagram](https://github.com/tuminguyen/PWP/blob/master/uploads/PWP-BYC-diagram.png)

The API offer users to book courts for different sports. Users can register and log in to the system with the unique username. On login, they can view and choose the sport as well as the desired date. System will then list out all the slots, including _"booked"_ and _"free"_ by using 2 different colors to easily distinguish them. 

There are several courts for one sport and each court has multiple time slots. From that, user will have many options to choose for their booking. After making the confirmation, booking will be saved to the user account reservation list, which they can check/see it later. System will also send an email to the user with the booking information, for example: _booking number_, _reservation date and time_, _username_, _court_. In the reservation list, user can delete the reserved slots whenever they want as long as they cancel the shift before 6 hours of the starting time. Also, once logged in, user can update their profile, basic information, avatar, and view their booking history.

## API Uses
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

## Related Works
**Play.fi:**
As mentioned earlier, this work resembles play.fi, which utilizes REST APIs with HTTP protocol specifically GET and POST for different functionalities, namely signup, signin and display courts' availability, view the booking history, etc., 

Client can use the API via portal (web interface). They can interact by clicking or typing (when log in). For example, to book a court, the client need to login _(click and type)_, pick sport _(click)_, pick date _(click)_, pick time slot _(click)_ and confirm button _(click)_.

## API design
#### Resource table
|  Resource name       | Resource url | Resource description |
|:-------------------: |:------------:|:--------------------:|
|users|/api/users/|Get all users or create a new user|
|user by ID|/api/users/{username}|Get, edit or delete a user|
|sports|/api/sports/|Get all sports from database or add a new sport in database|
|sport by name|/api/sports/{sport_name}|Get or delete a sport|
|sport courts|/api/sports/{sport_name}/courts/|Get all courts of a sport|
|court by ID|/api/sports/{sport_name}/courts/{court_no}/|Get, edit or delete a court|
|courts by input_date (collection)|/api/sports/{sport_name}/{input_date}/courts/freeslots/|Get all freeslots of all courts of a sport and input date from database|
|court by input_date and court_no (item)|/api/sports/{sport_name}/{input_date}/courts/{court_no}/freeslot/|Edit freeslot of a court for specific sport and input date in database|
|Reservations|/api/users/{username}/reservations/|Get all reservations or add a new reservation|
|Reservation by ID|/api/users/{username}/reservations/{id}|Get or delete a reservation|


#### Uniform Interface

|         | **GET**|**PUT**|**POST**|**DELETE**|
|:------: |:------:|:-----:|:-------:|:------:|
|/api/users/|Get all users||Create new user||
|/api/users/{username}|Get a single user|Request for edit of a user's details||Request for user deletion|
|/api/sports|Get all sports||Add a new sport||
|/api/sports/{sport_id}/|Get a sport|Edit a sport||Delete a sport|
|/api/sports/{sport_id}/courts/|Get all sports of a court||||
|/api/sports/{sport_id}/courts/{court_no}/|Get a court|Edit a court's details||Delete a court|
|/api/sports/{sport_id}/{input_date}/courts/freeslots/|Get all freeslots of all courts of a sport and input date from db||||
|/api/sports/{sport_id}/{input_date}/courts/{court_no}/freeslot/||Edit freeslot of a court for specific sport and input date in db|||
|/api/users/{username}/reservations/|Get all reservations||add a new reservation||
|/api/users/{username}/reservations/{id}|Get a reservatio|Edit reservation||Delete a reservation|
