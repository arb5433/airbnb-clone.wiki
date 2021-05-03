![image](https://user-images.githubusercontent.com/74081636/116940998-da92c880-ac3c-11eb-864d-e3f3048ea6ec.png)

# Tables

## `users`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
username | string | not null, unique
email | string | not null, unique
profilePic | string |
hashedPassword | string | not null
created_at | timestamp | not null
updated_at | timestamp | not null

## `postings`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
city | string | not null
address | string | not null, unique
buildingType | int | foreign key, not null
numGuests | int | not null
numBeds | int | not null
numBathrooms | int | not null
mainImageUrl | string | 
description | string | not null
title | string | not null
price | number | not null

## `buildingTypes`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
type | varchar | not null

## `availableDates`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
postingId | int | foreign key, not null
date | date | not null

## `images`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
postingId | int | not null
imageUrl | varchar | not null

## `bookings`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
userId | int | foreign key, not null
dateId | int | foreign key, not null
postingId | int | foreign key, not null

## `postingReviews`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
postingId | int | foreign key, not null
userId | int | foreign key, not null
rating | int | not null
review | string | not null

## `userReview`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
userId | int | foreign key, not null
reviewerId | int | foreign key, not null
ratings | int | not null
review | string | not null
host | boolean | not null



