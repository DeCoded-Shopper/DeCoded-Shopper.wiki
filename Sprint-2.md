Requirement Analysis

User Stories

<h4><strong>Sprint 2: User Story</strong></h4><figure class="table">

Identifier | User Story
-- | --
US-1 | As a registered user who is signed into the website, I should reach the landing page.
US-2 | As a user, I want to be able to connect with other user's.
US-3 | As a user, I want to be able to access profile.
US-4 | As a user, I want to be able to add products to wish-list.
US-5 | As a user, I want to be able to search for a product.

</figure>

<figure class="table">

Identifier | User Acceptance Test
-- | --
US-1 | Given that I am a registered user that has signed in to the website, I can be able to login.
US-2 | Given that I am a user who has logged in and should reach the landing page.
US-3 | Given that I am a user when I am on the home page, I can be able to search, go to profile and go to wish-list.
US-4 | Given that I am a registered user that has logged in to the website and I can be able to see wish-list with the items that the user has added as their favorite.
US-5 | As a user, you can be able to see the match of the background color which is grey with the products and see the images as circular rather than squares overlapping.

</figure>

## High Level Architecture

The user interacts with the shopping list user interface by providing inputs in the form of typing and pressing (sign up and logging in), the user's data is saved onto the firebase database and they can do remember the password whenever they want to login. A user can search for a product and can also connect with other users'.

![High_Level_Architecture drawio](https://user-images.githubusercontent.com/101892631/192809848-b899dcac-d306-4b02-956d-86e7aa09701e.png)

## Activity diagram
![image](https://user-images.githubusercontent.com/70763506/189345638-0d8b141e-a770-48dd-9ce2-2fa071d971ec.png)

## State Machine diagram

![image](https://user-images.githubusercontent.com/70763506/189345742-8599299a-8806-41ca-a266-49eea21954c9.png)

## Sequence diagram

![image](https://user-images.githubusercontent.com/70763506/189345803-f3885b0f-7f22-42e9-a79c-b04a687fc642.png)

## Deployment Diagram

![Depl](https://user-images.githubusercontent.com/101892631/189415489-5d6df553-26bd-4542-a9ee-d939bec7601c.png)

## Component Diagram

![C](https://user-images.githubusercontent.com/101892631/189415827-15e921ea-9ccd-4706-ba6d-f09bfe99bbbb.png)

## Class Diagram

![Class](https://user-images.githubusercontent.com/101892631/189416051-fa32cd65-2a70-4271-8fd3-5242a513eefa.png)

## User case

![User_Case](https://user-images.githubusercontent.com/101892631/192811148-96d32b04-10d2-4d48-ac51-68d63fca07f3.jpeg)

## ERD diagram

![erd](https://user-images.githubusercontent.com/101892631/192811993-dd92d3f6-ab87-4be1-bf50-b4f36c461f89.png)

Proof of Scrum

07/09/2022

Singo raised the point of having finished making the wish-list buttons to work and finished documentation. Sizwe suggested the usage of firebase as a database which everyone agreed upon.

08/09/2022

We had a meeting with the client and he reflected to us on what lacked on the website and what he was impressed with.

09/09/2022

Sizwe was dealing with firebase database and had some issues that appeared.

10/09/2022

Singo, Mohammed and Khano researched about firebase to assist Sizwe with the issue that had arisen. A solution wasn't found by then.

11/09/2022

Khano suggested focusing on doing other parts that didn't require database for the time being.

13/09/2022

Mohammed had started with the search functionality. Singo had been implementing testing for the website.

15/09/2022

Singo and Khano were able to implement background color and pictures to have circular edges.

19/09/2022

Mohammed was able to make search functionality to work. Database was still a problem with Sizwe.

20/09/2022

Sizwe was implementing diagrams that were missing in sprint 1 into sprint 2.

22/09/2022

Sizwe was able to make database work for his own branch but testing in Singo's case was failing so they had to hold and not push it to main.

25/09/2022

Singo acquired access to the database.

26/09/2022

Mohammed focused on categories user story while Sizwe was trying to do a landing page after registering a user.

Sprint review
* The client and the group had a meeting on the 29 of September due to the client being occupied on the day of presentation, the client was impressed with the work done.

Sprint retrospective
* The group members met and discussed on WhatsApp on the 29 of September to discuss about the issues that were happening during sprint 2. It was discussed on solutions to this issue of communication and not having common ground as members of the same group.