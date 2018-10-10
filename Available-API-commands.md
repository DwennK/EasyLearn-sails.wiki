## Postman
You can use [Postman](https://www.getpostman.com/) to easily make resquest to this API.

You can also make requests directly from your web browser if you want, and you'll get the results as JSON.
When _creating/updating/deleting_ new datas, you'll receive the data _created/updated/deleted_ as a response.

## Credentials
Here is a test account that have ~25 cards in the category 2. (School)


`E-mail : Dwenn@live.fr`

`Password : Dwenn`



## Connect to the API and get a token
To connect, you have to send a PUT resquest to the login API endpoint

`
PUT /api/v1/entrance/login
`

in header, you have to send these values: 

`emailAddress : YOUREMAIL`

`password : YOURPASSWORD`

You will receive the TOKEN, by the response header.

Here is a picture to show you how : ![Postman Connect](http://image.noelshack.com/fichiers/2018/40/5/1538734898-screenshot-1.png)


## Get available lessons (only once the user is connected)

`
GET /categories/find
`

You will receive all the categories.

## Get cards from a lesson
`
GET /cartes/find?limit=XX?numCategories=YY
`

Where `XX` is the number of cards you want to get, provided there is enough already created.
If you do not specify the number of cards you want, the default number is 20.

Where `YY` is the identifier of the category model's card you want to get..

A user can only find his own cards.

--------------------------
## Get all word owned by the user
`
GET /mots/find
`

Get all the words of the current user.
--------------------------


##  Modify cards compartiment from a specific lesson
`
GET /cartes/update/?numMotsRecto=XX&numMotsVerso=XX
`

Where `XX` is the number of cards you want to get, provided there is enough already created.
If you do not specify the number of cards you want, the default number is 20.

A user can only update his own cards.