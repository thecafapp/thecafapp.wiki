This page serves as an overview of concepts that are universal among all the different parts of The Caf App.

## Users

A user is a [Firebase](https://firebase.com)-registered account whose data is stored in [MongoDB](https://mongodb.com).  Their associated data may include their name, [Firebase UID](https://firebase.google.com/docs/auth/web/manage-users), [point value](#points), and collected [badges](#badges).  

## Meal Ratings

Meal ratings are a representation of a single [user](#users)'s overall opinion of the foods they ate during a [mealtime](#mealtimes) at the Caf.  They are stored in [MongoDB](https://mongodb.com) during the mealtime they are associated with, and are transitioned via [AWS Lambda](App-Structure-Overview#long-term-data-storage) to a long-term storage solution after the mealtime ends.

## Food Ratings