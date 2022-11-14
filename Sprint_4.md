# Overview
The shopping list website is a website application that allows a user to shop for items by looking at possible products available, being able to register an account that can add these products to the wish-list by the user's choice, seeing their individual prices and total prices altogether to fit the user's ideal amount.

## DeCoded Shopper
DeCoded Shopper is a website where users can register, login and be able to add products to their wish-list. Users have a profile page, can logout out of the website and can be able to see the total price of the items on wish-list, the user can also remove all items or an item on the wishlist at will and also see their prices on the products page before adding them.

## High level overview

### **User stories**

### Sprint 4: User Story 

<figure class="table">

Identifier | User Story
-- | --
US-1 | As a user,i must be able to see price when i am in the home page
US-2 | As a user,i must be able to see short products name in the wishlist
US-3 | As a user,i must be able to see centred names in the wishlist 

</figure>

### User Acceptance Test

<figure class = "table">

Identifier | User Acceptance Test
-- | --
US-1 | Given I am in the home page i must be able to see the price of item when i am shopping.
US-2 | Given that their item int the wish-list i must be able to see shorter names when i am checking.
US-3 | Given the wish-list has items the names of the items must be centred when i am checking.

</figure>

## High Level Architecture

The shopping list user interface provides buttons and input forms which allow the user to register and log into the webpages and the database. Important information is kept (such as password, email, full name and phone number) so that it is easy to resend the information to the user and also them remembering their details.  For each interaction or request made by the user, the front-end communicates with the back-end through a firebase database and makes appropriate queries, depending on whether the query was successful or not, the back-end provides feedback to the front-end by showing the new page or rather staying on that page.

***

![Diagram1](https://user-images.githubusercontent.com/101892631/198408038-52f61d39-6248-4cb9-9fbd-98452245b64b.svg)

### Activity Diagram
***

![Diagram2](https://user-images.githubusercontent.com/101892631/198408077-c5572191-360b-42d5-a1be-f7d0ce653e25.png)

### State Machine Diagram
***

![State](https://user-images.githubusercontent.com/101892631/198581393-33594715-3ae9-4e54-a85d-80d3209eddc4.png)

### Sequence Diagram
***

![Diagram3](https://user-images.githubusercontent.com/101892631/198408138-2fddf98e-e343-406b-ae35-daf13458ba0a.png)

### Deployment Diagram
***

![Diagram4](https://user-images.githubusercontent.com/101892631/198408154-a567abb8-ba7c-43e3-ada1-a82a4cde7f23.png)

### Component Diagram
***

![Diagram5](https://user-images.githubusercontent.com/101892631/198408180-e5ace7cc-f5b5-4822-aae0-62b5d6d2860f.png)

### Class Diagram
***

![Class_Diagram](https://user-images.githubusercontent.com/101892631/198581138-634e9a25-f161-44fb-a62c-2a90e7481ad3.png)

### User case
***

![Diagram6](https://user-images.githubusercontent.com/101892631/198408208-fd741318-b40e-4013-a794-9550dc66ecb8.png)

### ERD Diagram
***
![ERD Diagram](https://user-images.githubusercontent.com/101892631/198574460-b3a19549-a2c2-4312-b7b6-2ca447ef1ae7.png)


<h3 align="center"> <u> <b> Proof of Scrum </b> </u> </h3>

<h3 align="center"> <u> Sprint Planning </u> </h3>

<h3 align="center"> <u> Date: 13 October 2022 </u> </h3>

* We met our client, Mr Rotondwa and he briefed us about the project, what he is expecting from the group, what he has been impressed with regarding previous sprints and also what he expects for sprint 4. He gave us 3 user stories to complete we had to include the prices in the home screen and also reduce the name of the products in the wishlist and centering the names before the 22nd of October.

<h3> <b> Daily Scrum </b> </h3>

<h3 align="center"> <u> 14/10/2022 </u> </h3>

We had a sprint retrospective about what had to be changed for better progress regarding the group and what we lacked in the previous sprint, which lead to us losing grades. and each member in the group was choose which user story they will focus on

<h3 align="center"> <u> 17/10/2022 </u> </h3>

We did a daily report on the progress each member made due to the work load the was no must of work done on this day

<h3 align="center"> <u> 18/10/2022 </u> </h3>

we met on Whatsapp and each member gave a report on where they were with their uses-stories Khano managed to display the price but they some where giving wrong prices so he had to go and debug Tshavha was trying to reduce the names of the products in a meanful way some names were not making sense and sizwe and mo managed to centre the names but the where waiting on tshavha to make it perfect

<u> 19/10/2022 </u>

we met and khano managed to figure out how to make the the appear in all the products and in a correct format tshavha managed to shorten the names in a meaningful way that gave sizwe and mo a chance to be able to centre all the names in the wish-list as the names are now shorter

<u> 20/10/2022 </u>

Everyone was given a task to go and write a test for there user-stories and they gave a report at the end of the day most of the test were failing on this day so the work was pushed for the following day 

21/10/2022

The tests were working but the code coverage was still at 50% so we were all given a task to try and improve the code coverage before we go for the marking and the sprint review  

***

###  <u> sprint review </u>

We met with the client on the 28/10/2022 and showed him the progress we have made on the project, he showed being impressed with the work done.

### <u> sprint retrospective </u>

we met on the 28th October 2022 to see how we worked on the last sprint and a what we have to do before the last marking to make everything perfect

### <U> backlog refinement </u>

we met on the 28th October 2022 and made some changes in the backlog to see what is remaining before the last making and we are only left with a few polishing before the website is deployed 
