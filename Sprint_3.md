<h2> Overview </h2>

This project is a shopping list website application, where user's can create, login and be able to manipulate things on their account.

<h2> DeCoded Shopper </h2>

DeCoded Shopper is a web application where users can register, login and be able to add products to their wish-list. Users have a profile page, can logout of the website and can be able to see the total price of the items on wish-list.

<h2> High Level Overview </h2>

<h2> Sprint 3 </h2>

<h3> User stories </h3>

<h4><strong> Sprint 3: User Story </strong></h4> <figure class="table">

Identifier | User Story
-- | --
US-1 | As a user, I can be able to see the total price of items on wish-list.
US-2 | As a user, I can be able to remove an item on wish-list that, I don't want.
US-3 | As a user, I should be able to clear all items on wish-list.
US-4 | As a user, I want to be able to go back to the home page.
US-5 | As a user, I can see recommendations on my account of items that are within my interest.

</figure>

<hr>

<figure class = "table">

Identifier | User Acceptance Test
-- | --
US-1 | Given I have items on the wish-list i must be able to see their total cost when i enter the wish list.
US-2 | Given their are items items in the wish-list i must be able to remove them when i click remove button.
US-3 | Given the wish-list has items i must be able to clear them all when i click the clear all button.
US-4 | Given i am at another screen i must be able to go back to home screen when i click on the name of the site.
US-5 | Given i am a returning user i must be able to see recommendation of item when i log in.

</figure>

<h2> High Level Architecture </h2>

The shopping list user interface provides buttons and input forms which allow the user to register and log into the webpages and the database. Important information is kept (such as password, email, full name and phone number) so that it is easy to resend the information to the user and also them remembering their details.  For each interaction or request made by the user, the front-end communicates with the back-end through a firebase database and makes appropriate queries, depending on whether the query was successful or not, the back-end provides feedback to the front-end by showing the new page or rather staying on that page.

![HighLevelArchitecture](https://user-images.githubusercontent.com/101892631/195177794-65e3240d-e803-4b46-bcbd-9eb93fc136bf.png)

<h2> Activity Diagram </h2>

![Activity_Diagram](https://user-images.githubusercontent.com/101892631/195178488-395b8d1c-59d3-484a-98e2-8e91e0c6af2c.png)

<h2> State Machine Diagram </h2>

![Statemachine](https://user-images.githubusercontent.com/101892631/195178682-10ac129f-6c56-4b85-8e12-d581807d8a63.png)

<h2> Sequence Diagram </h2>

![Sequence_Diagram](https://user-images.githubusercontent.com/101892631/195178770-d7ab3f47-2032-485d-a575-4eb876e51c7c.png)

<h2> Deployment Diagram </h2>

![DeploymentDiagram](https://user-images.githubusercontent.com/101892631/195179290-af0c8938-0448-4b9f-8fe5-97bf0ac86c6b.png)

<h2> Component Diagram </h2>

![DBdiagram](https://user-images.githubusercontent.com/101892631/195179628-ec033a40-8e4d-4312-822c-4799360d4623.png)

<h2> Class Diagram </h2>

![189416051-fa32cd65-2a70-4271-8fd3-5242a513eefa](https://user-images.githubusercontent.com/101892631/195902618-3f23a6d4-3e80-4190-b769-3579ea493c8c.png)

<h2> User case </h2>

![192811148-96d32b04-10d2-4d48-ac51-68d63fca07f3](https://user-images.githubusercontent.com/101892631/195902625-4419c889-b504-4930-a057-4e5da9ffa108.jpeg)

<h2> ERD Diagram </h2>

![192811993-dd92d3f6-ab87-4be1-bf50-b4f36c461f89](https://user-images.githubusercontent.com/101892631/195902639-3aec3cdb-e3a3-4e21-9a3e-2d473dd02606.png)


<h2 align="center"> Proof of Scrum </h2>

<h2> Sprint Planning </h2>


<p align="center"> Date: 29 September 2022 </p>

* We met our client, Mr Rotondwa and he briefed us about the project, what he is expecting from the group, what he has been impressed with regarding previous sprints and also what he expects for sprint 3. He gave us 5 user stories to complete before the 11th of October.

<h3> Daily Scrum </h3>

<p align="center"> Date: 29 September 2022 </p>

We had a sprint retrospective about what had to be changed for better progress regarding the group and what we lacked in the previous sprint, which lead to us losing grades.

<p align="center"> Date: 30 September 2022 </p>

Issuing out user stories to all the group members.

<p align="center"> Date: 2 October 2022 </p>

Singo and Khano researched about firebase database so that they can implement more products rather than the limited amount of 20.

<p align="center"> Date: 3 October 2022 </p>

Mohammed started his user story of centering products on wish-list and was able to finish it on that very day.

<p align="center"> Date: 4 October 2022 </p>

Singo and Khano started looking into the user story of recommendation.

<p align="center"> Date: 5 October 2022 </p>

Mohammed and Sizwe tried finding solutions to finding the total of the products' prices on wish-list. Mohammed added icons for removing an item and a button for removing all items.

<p align="center"> Date: 7 October 2022 </p>

Singo and Khano were researching on testing and finding ways to balance the user stories with test cases.

<p align="center"> Date: 8 October 2022 </p>

Mohammed implemented the logout button.

<p align="center"> Date: 9 October 2022 </p>

Sizwe has been researching and implementing possible solutions with the issue of summation on wish-list but ended up raising the point of it being an issue on Taiga.

<p align="center"> Date: 10 October 2022 </p>

Singo, Khano and Mohammed were trying to implement the summation issue together, Sizwe focused on documenting data that was present. Singo and khano finished all user stories.

<p align="center"> Date: 2 October 2022 </p>

Singo and Khano focused on testing.

<h3> Sprint Review </h3>

We met with the client on the 11/10/2022 and showed him the progress we have made on the project, he showed being impressed with the work done.

<h3> Sprint Retrospective </h3>

We met and spoke on the topic of things that we could improve on for our last sprint and we came to the decision of working on time.

<h3> Backlog Refinement </h3>

We met and made some changes in the backlog to the in coming sprint.