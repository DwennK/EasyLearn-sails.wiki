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
GET /cartes/find?limit=XX&numCategories=YY
`

Where `XX` is the number of cards you want to get, provided there is enough already created.
If you do not specify the number of cards you want, the default number is 20.

Where `YY` is the identifier of the category model's card you want to get.

A user can only find his own cards.
Response exemple : 
`[
  {
    "id": 6,
    "compartiment": 3,
    "nbFois": 0,
    "numCategories": {
      "id": 2,
      "libelle": "School",
      "numUtilisateurs": 1
    },
    "numMotsRecto": {
      "id": 7,
      "libelle": "Règle",
      "numLangues": {
        "id": 1,
        "libelle": "French"
      }
    },
    "numMotsVerso": {
      "id": 9,
      "libelle": "Regola",
      "numLangues": {
        "id": 3,
        "libelle": "Italian"
      }
    }
  },`


## Get all the words of the current user.
`
GET /mots/find
`



##  Update Cards
`
GET /cartes/update/?id=1&numMotsRecto=XX&numMotsVerso=YY&compartiment=ZZ
`

Where `XX`  and `YY` is the ID of the word you want to modify. (It's useful if you created a card with the wrong word IDs)

`ZZ` Is the Compartiment you want to move the card to.

A user can only update his own cards.