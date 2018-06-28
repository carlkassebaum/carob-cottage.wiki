## Model UML

![Model UML](https://github.com/carlkassebaum/carob-cottage/blob/master/documentation/software_architecture/Model_UML.png)

The models this project can be found in:
```
documents/software_architecture/architecture.pub
```
## Attribute Description

#### Booking Model

<table>
  <tr>
    <th> Name:Type </th><th> Name:Type </th><th> Name:Type </th>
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
    <td>- email: string</td>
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

</table>

