## Model UML

![Model UML](https://github.com/carlkassebaum/carob-cottage/blob/master/documentation/software_architecture/Model_UML.png)

## Attribute Description

#### Booking Model
This captures all required information for bookings in the system. 
<table>
  <tr>
    <th> Name:Type </th><th> Description </th><th> Setter/Getter? </th>
  </tr>
  <tr>
    <td>- name: string</td>
    <td>The name of the customer placing the booking</td>
    <td>Both</td>
  </tr>

  <tr>
    <td>- postcode: string</td>
    <td>The post code of the customer placing the booking (optional)</td>
    <td>Both</td>
  </tr>

  <tr>
    <td>- country: string</td>
    <td>The post code of the customer placing the booking (optional)</td>
    <td>Both</td>
  </tr>

  <tr>
    <td>- contact_number: string</td>
    <td>Contact number for the customer (must be valid)</td>
    <td>Both
    </td>
  </tr>

  <tr>
    <td>- email_address: string</td>
    <td>Customer email address (must be valid)</td>
    <td>Both</td>
  </tr>

  <tr>
    <td>- number_of_people: integer</td>
    <td>The number of guests expected for the booking. Must be between 1 and 5 inclusive.</td>
    <td>Both</td>
  </tr>

  <tr>
    <td>- estimated_arrival_time: string</td>
    <td>The expected arrival time of the customer</td>
    <td>Both</td>
  </tr>

  <tr>
    <td>- preferred_payment_method: string</td>
    <td>The method the customer would prefer to use to pay (cash on arrival, direct debit)</td>
    <td>Both</td>
  </tr>

  <tr>
    <td>- arrival_date: date</td>
    <td>The date the customer shall arrive</td>
    <td>Both</td>
  </tr>

  <tr>
    <td>- departure_date: date</td>
    <td>The date the customer shall leave</td>
    <td>Both</td>
  </tr>

  <tr>
    <td>- cost: integer</td>
    <td>The total cost of the booking at the time it is placed</td>
    <td>Both</td>
  </tr>

  <tr>
    <td>- status: string</td>
    <td>Is the booking 'Reserved', 'Booked', 'Deleted'</td>
    <td> Both </td>
  </tr>

</table>

#### PriceRule Model

<table>
  <tr>
    <th> Name:Type </th><th> Description </th><th> Setter/Getter? </th>
  </tr>
  <tr>
    <td>- name: string</td>
    <td>The name of this price rule</td>
    <td>Both</td>
  </tr>

  <tr>
    <td>- value: integer</td>
    <td>The core price for this rule</td>
    <td>Both</td>
  </tr>

  <tr>
    <td>- period_type: string</td>
    <td>Is the price ‘fixed’ or charged ‘per night’? </td>
    <td>Both</td>
  </tr>

  <tr>
    <td>- min_number_of_people: integer</td>
    <td>The minimum number of people this rule applies to</td>
    <td>Both</td>
  </tr>

  <tr>
    <td>- max_number_of_people: integer</td>
    <td>The maximum number of people this rule applies to</td>
    <td>Both
    </td>
  </tr>

  <tr>
    <td>- start_date: date</td>
    <td>The starting date for this rule (the rule applies starting from the night of the date)</td>
    <td>Both</td>
  </tr>

  <tr>
    <td>- end_date: date</td>
    <td>The end date for this rule (the rule applies starting from the end of the date)</td>
    <td>Both</td>
  </tr>
</table>

#### Administrator Model

<table>
  <tr>
    <th> Name:Type </th><th> Description </th><th> Setter/Getter? </th>
  </tr>
  <tr>
    <td>- name: string</td>
    <td>Administrators name</td>
    <td>Both</td>
  </tr>

  <tr>
    <td>- password_digest: string</td>
    <td>Administrators password digest</td>
    <td>None</td>
  </tr>

  <tr>
    <td>- email_address: string</td>
    <td>Adminstrators email address</td>
    <td>Both</td>
  </tr>

</table>
