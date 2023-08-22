# Account Check

Check if account existing / correct password

**URL** : `/api/accountcheck`

**Method** : `GET`

**Auth required** : NO

**Requiered Parameters** : "email", "password" | `/api/accountcheck?email=EMAIL&password=PASSWORD`

## Success Response

**Code** : `200 Account exist, Password Correct`

## Password Invalid

**Code** : `401 Account exist but password is incorrect`

## Account not existing

**Code** : `404 Account not existing / E-Mail not found at Database`

## Unknown Error

**Code** : `500 Error while exeuting`

## Missing Parameters

**Code** : `400 Missing email or password parameter`