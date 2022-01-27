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

1. Booking sport shift over the world.
- Choose country
- choose city
- choose center
- same process

2. Booking ticket in cinema
- Choose the cinema
- choose movie
- choose time
- choose seats

3. Booking the doctor appointment
- Choose doctor
- Choose date
- Choose time

4. Booking car parking lot
- Choose the parking place
- Choose the date
- Choose the time
- Choose the lot

## Related Works
