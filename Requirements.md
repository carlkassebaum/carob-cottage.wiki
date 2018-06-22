# Functional Requirements
## Website - Front End
### General Information
* The system shall provide the following information to users: 
  * Historical Information about the property
  * Appropriate photo gallery of photos
  * Terms and Conditions of the property
  * 
### Booking System
* The system shall allow clients to request days to book using a calendar.
* A price estimation for the clients booking shall be displayed to the client on request.
* Bookings shall be sent to the administrator via email
* The Booking System shall receive the following mandatory information from clients upon request: 
  * Name
  * Postcode (optional) 
  * Country
  * Telephone
  * Email (must match email regex)
  * Number of people
  * ETA (after 2pm)
  * Preferred payment method: 
    * Cash on arrival
    * Direct debit
* Customers shall receive a confirmation email upon placing a booking request, outlining: 
  * Cost
  * Dates
  * Number of people
  * ETA 
  * Email
* The calendar shall synchronise with AirBNB, and any additional services which are available
## Location
### Mandatory Requirements
* The system shall display a map with the location of Carob Cottage on it, along with key locations of places of interest
* The system shall allow users to toggle key locations based on walking distance, 10 minute drive, half an hour drive, and an hours drive. 
### Nice to Have
* The system may allow the administrator to add/remove key locations from the key locations map
* The system shall display users with a list of key places of interest, providing: 
  * Key places of interest
  * Descriptions of places
* The system shall provide a link to barossa.com 
#### Nice To Have
* The system shall allow users to send messages to the host 

## Website - Administrative Control 
### Mandatory Requirements
* Upon receiving a booking request, the system shall allow the administrator to approve the booking or reject the booking.
* The system shall allow the administrators to add and remove bookings.
* The system shall allow the administrator to change price rates.
* The system shall have a separate login for various administrators. 

# Non-functional Requirements 
* The system should respond to all client requests within 5 seconds.
* The system should be able to handle 10 simultaneous clients.
* The system should protect the data of the book-in system and only allow access to the authorised administrator. 
* The system should be advertised using Google Advertising
* The system should appear appropriately on mobile, tablet and desktop devices, regardless of screen size