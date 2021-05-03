# Frontend Routes and Display Pages

## `/`
* Main page users are sent to
* Has the search and login/signup clearly displayed at the top
* Displays possible bookings listed in ways which will help you navigate the page

## `/:cityName`
* Shows a google map picture of the area that you have searched for or clicked on
* Shows a list of potential posting relative to that area
* Has filter options on the list

## `/postings/:id`
* Displays an arrangement of any picture that are associated with the posting
* Gives details and information about prices and the posting itself
* Allows users to book a posting at a given date
* Shows ratings and reviews for the posting

## `/user/:id`
* Shows all of your user information and allows you to edit it
* Shows all bookings you have scheduled and some compact data associated with it 
* If looking at a page that is not the session user, will display some basic information and a list of reviews 
