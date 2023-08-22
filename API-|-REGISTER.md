# Account Check

Check if account existing / correct password

**URL** : `/api/register`

**Method** : `POST`

**Auth required** : YES

**Requiered Parameters** : "apikey" (located at Config), "discordid", "username" (More then 3 character and less then 25), "email", "password" (More then 8 Characters and less then 129) | `/api/register?apikey=API_KEY_FROM_CONFIG&discordid=DISCORDID&username=USERNAME&email=EMAIL&password=PASSWORD`

## Success Response

**Code** : `200 Account exist, Password Correct`

```
{
  code: "200",
  error: "SUCCESS"
}
```

## Invalid Auth Key

**Code** : `401 the API key is wrong`

```
{
  code: "401",
  error: "Invalid API key"
}

```
## Unknown Error

**Code** : `500 Error while exeuting`

```
{
  code: "500",
  error: "ERROR SHOWEN HERE"
}

```

## Missing Parameters / Error

**Code** : `400 Missing Parameter or details error`

```
{
  code: "404",
  error: "MISSING PARAMETER SHOWEN HERE"
}
```
