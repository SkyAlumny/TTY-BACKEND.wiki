# API DOCS

ℹ️ You can find the inbuild API in [routes/api.js](https://github.com/SkyAlumny/LawinServerV2-Modified/blob/main/routes/api.js)

# API

Used to check if the API is online

**URL** : `/api`

**Method** : `GET`

**Auth required** : NO

**Data constraints**

```json
{
    "currentDate": "[SHOWS THE CURRENT DATE]",
    "status": "[RETURN ONLINE]"
}
```

**Data example**

```json
{
"currentDate":"2023-08-22T17:41:42.200Z",
"status":"online"
}
```

## Success Response

**Code** : `200 OK`

**Content example**

```