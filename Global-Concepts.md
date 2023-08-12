This page serves as an overview of concepts that are universal among all the different parts of The Caf App.

## Users

A user is a [Firebase](https://firebase.com)-registered account whose data is stored in [MongoDB](https://mongodb.com).  Their associated data may include their name, [Firebase UID](https://firebase.google.com/docs/auth/web/manage-users), [point value](#points), and collected [badges](#badges).  

## Meal Ratings

A "meal rating" may refer to one of two things:

1. A representation of a single [user](#users)'s overall opinion of the foods they ate during a [mealtime](#mealtimes) at the Caf
2. The overall calculated average of all users' ratings of a mealtime

Both types of meal ratings are stored in [MongoDB](https://mongodb.com) during the mealtime they are associated with, and the overall average is transferred via [AWS Lambda](App-Structure-Overview#long-term-data-storage) to a long-term storage solution after the mealtime ends.

## Food Ratings

A "food rating" may refer to one of two things:

1. A singular rating of a menu item as submitted by a [user](#users)
2. The overall calculated average rating of a menu item from all ratings ever given of that item

When a food rating is submitted by a user, it is instantly averaged into the existing value of that menu item's current rating.  Averaged food ratings are stored long-term in [MongoDB](https://mongodb.com) and are also archived at the end of each meal in [long-term storage](App-Structure-Overview#long-term-data-storage) for the purpose of tracking menu item popularity over time.

## Mealtimes

A mealtime is either breakfast, lunch, or dinner.  The data associated with a mealtime includes average [meal rating](#meal-ratings), number of meal ratings, menu items, name, and start and end times.  The base data for mealtimes is fetched directly with a [web scraper](Web-Scraping-Policies) that goes to MC's website.  Mealtime data is archived in [long-term storage](App-Structure-Overview#long-term-data-storage).

## Points

Points are a score tied to each [user](#users) that is a representation of that user's [food ratings](#food-ratings) and [meal ratings](#meal-ratings).  Each food rating grants a user 1 point and each meal rating grants 10 points.  Ratings must be manually purged at the end of each year.  Certain point values ~~are~~ _will be_ tied to specific [badges](#badges).

## Badges

> _This is a stub that should be expanded upon._

Badges are an **in-beta** award system that for the moment only works by manually assigning badges to a [user](#users) in the [admin panel](Frontend-Pages#admin-panel) but will hopefully hook in by either Lambdas or [Serverless Functions](App-Structure-Overview#serverless-backend) in the future to be automatically assigned to certain actions.  Badges can be seen in the UI on a user's [profile page](Frontend-Pages#user-profile).

## Memos

> _This is a stub that should be expanded upon._

Memos are the messages that are displayed as announcements on the [homepage](Frontend-Pages#homepage) directly above the "Other Dining" section.  They are designed to announce downtime, schedule changes, and other such things.  