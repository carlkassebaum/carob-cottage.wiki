# Functional Requirements
## General Information
#### Mandatory Requirements
* The system shall provide the following information to users: 
  * Historical Information about the property
  * Appropriate photo gallery of photos
  * Terms and Conditions of the property
  * Features of the property
  * Information about the owner
  * Great Reviews from the guest book
  * A link to the company Facebook page
## Booking System
#### Mandatory Requirements
* The system shall allow clients to quickly check availability through the site toolbar.
* The system shall allow clients to request days to book using a calendar.
* A price estimation (explicitly stating AUD) for the clients booking shall be displayed to the client on request.
* The user will be required to provide: 
  * Name
  * Postcode (optional) 
  * Country
  * Telephone
  * Email
  * Number of people
  * ETA (after 2pm)
  * Preferred payment method: 
    * Cash on arrival (Option 2)
    * Direct debit    (Option 1)
  * Arrival Date
  * Departure Date 
* The user must accept the terms and conditions prior to placing a booking.
* The system must alert clients if they enter their email address incorrectly, or omit required information 
* Customers shall receive a confirmation email upon placing a booking request, outlining: 
  * Cost
  * Dates
  * Number of people
  * ETA 
  * Email
* The calendar shall synchronise with AirBNB, and any additional services which are available.
## Location
#### Mandatory Requirements
* The system shall display a map with the location of Carob Cottage on it, along with key locations of places of interest.
* The system shall allow users to toggle key locations based on walking distance, 10 minute drive, half an hour drive, and an hours drive. 
* The system shall display users with a list of key places of interest, providing: 
  * Key places of interest.
  * Descriptions of places.
* The system shall provide a link to barossa.com.

#### Desired Requirements
* If the administrator accepts the booking request, the system shall automatically send an email to the user, outlining all details usually sent by the administrator to the client, outlining in the "Client Approval Documentation" Wiki page. 

## Website - Administrative Control 
#### Mandatory Requirements
* Upon receiving a booking request, the system shall allow the administrator to approve the booking or reject the booking.
* The system shall allow the administrators to add and remove bookings.
* The system shall allow the administrator to change price rates.
* The system shall have a separate login for various administrators. 
* The system may allow the administrator to add/remove key locations from the key locations map.
#### Desired Requirements
* The system shall keep a log of all booking requests received through it, and provide an intuitive way to display these. 

# Non-functional Requirements 
* The system should respond to all client requests within 5 seconds.
* The system should be able to handle 10 simultaneous clients.
* The system should protect the data of the book-in system and only allow access to the authorised administrator. 
* The system should be advertised using Google Advertising.
* The front end website of the system should appear appropriately on mobile, tablet and desktop devices, regardless of screen size.