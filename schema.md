

users

| Column name   | Data type     | Details       |
| ------------- | ------------- | ------------- |
| id            | int           | not null      |
| session token | string        | ??allow nil   |
| password_digest| string       | not null      |
| uysername| string       | not null      |

events

| column name   | data type     | detials       |
| ------------- | ------------- | ------------- |
| id            | int  | not null indexed  |
| userID|int |not null|
| name| string| not null index|
| start date| date or integer| not null|
| end date | date or integer| not null|
|categoryid| int | not null|
| tag id? | int | allow null|
|descriptionintro| string| not null|
| descriptionfull| string| not null|
| smallimageURL| string| not null|
| largeimageURL| string| not null|

usereventRegistrations JoinsTable

| column name   | data type     | detials       |
| ------------- | ------------- | ------------- |
| id            | int  | not null indexed  |
|userId | int| not null|
|eventid| int | not null|

usereventBookMarks JoinsTable

| column name   | data type     | detials       |
| ------------- | ------------- | ------------- |
| id            | int  | not null indexed  |
|userId | int| not null|
|eventid| int | not null|


category

| column name   | data type     | detials       |
| ------------- | ------------- | ------------- |
| id            | int  | not null indexed  |
| name| string | not null |
| length? | int | not null|??


???
tag

| column name   | data type     | detials       |
| ------------- | ------------- | ------------- |
| id            | int  | not null indexed  |
| name| string | not null |
| length? | int | not null|??

tagevent joins table

| column name   | data type     | detials       |
| ------------- | ------------- | ------------- |
| id            | int  | not null  |
| event id| int| not null |
| tagid | int | not null|

