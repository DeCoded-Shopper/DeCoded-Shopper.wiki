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

![Diagram1](https://user-images.githubusercontent.com/101892631/198408038-52f61d39-6248-4cb9-9fbd-98452245b64b.svg)

![Diagram2](https://user-images.githubusercontent.com/101892631/198408077-c5572191-360b-42d5-a1be-f7d0ce653e25.png)

![Diagram3](https://user-images.githubusercontent.com/101892631/198408138-2fddf98e-e343-406b-ae35-daf13458ba0a.png)

![Diagram4](https://user-images.githubusercontent.com/101892631/198408154-a567abb8-ba7c-43e3-ada1-a82a4cde7f23.png)

![Diagram5](https://user-images.githubusercontent.com/101892631/198408180-e5ace7cc-f5b5-4822-aae0-62b5d6d2860f.png)

![Diagram6](https://user-images.githubusercontent.com/101892631/198408208-fd741318-b40e-4013-a794-9550dc66ecb8.png)
