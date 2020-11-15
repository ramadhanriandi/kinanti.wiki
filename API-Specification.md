# Disease API

## Get All Diseases
- Endpoint : `/api/diseases`
- HTTP Method : `GET`
- Request Header :
	- Accept : `application/json`
- Response Body (Success) :
```
{
    "status": "success",
    "message": "Diseases Fetched",
    "data": [
        {
            "_id": "5fad0ca8366afc59745cbfdc",
            "name": "A",
            "description": "Desc A",
            "treatment": "Treat A",
        },
        {
            "_id": "5fad0cb5366afc59745cbfdd",
            "name": "B",
            "description": "Desc B",
            "treatment": "Treat B",
        },
    ]
}
```

## Get Disease by Id
- Endpoint : `/api/diseases/{diseases_id}`
- HTTP Method : `GET`
- Request Header :
	- Accept : `application/json`
- Path Variable :
	- `diseases_id` : string
- Response Body (Success) :
```
{
    "status": "success",
    "message": "Disease Details",
    "data": {
        "_id": "5fad0ca8366afc59745cbfdc",
        "name": "A",
        "description": "Desc A",
        "treatment": "Treat A",
    }
}
```

## Post Disease
- Endpoint : `/api/diseases`
- HTTP Method : `POST`
- Request Header :
	- Accept : `application/json`
- Request Body : (all fields are required)
```
{
	"name": "A",
	"description": "Desc A",
        "treatment": "Treat A",
}
```
- Response Body (Success) :
```
{
    "status": "success",
    "message": "New disease Added!",
    "data": {
        "_id": "5fad0ca8366afc59745cbfdc",
        "name": "A",
        "description": "Desc A",
        "treatment": "Treat A",
    }
}
```

## Update Disease
- Endpoint : `/api/diseases/{disease_id}`
- HTTP Method : `PUT`
- Request Header :
	- Accept : `application/json`
- Path Variable :
	- `diseases_id` : string
- Request Body : (all fields are optional)
```
{
	"name": "A",
	"description": "Desc A",
        "treatment": "Treat A",
}
```
- Response Body (Success) :
```
{
    "status": "success",
    "message": "Disease Updated Successfully",
    "data": {
        "_id": "5fad0ca8366afc59745cbfdc",
        "name": "A",
        "description": "Desc A",
        "treatment": "Treat A",
    }
}
```

## Delete Disease
- Endpoint : `/api/diseases/{disease_id}`
- HTTP Method : `DELETE`
- Request Header :
	- Accept : `application/json`
- Path Variable :
	- `diseases_id` : string
- Response Body (Success) :
```
{
    "status": "success",
    "message": "Disease Deleted",
}
```

## Search Diseases
- Endpoint : `/api/diseases/search`
- HTTP Method : `POST`
- Request Header :
	- Accept : `application/json`
- Request Body : (all fields are required)
```
{
	"names": ["A", "B"],
}
```
- Response Body (Success) :
```
{
    "status": "success",
    "message": "Search diseases result",
    "data": [
        {
            "_id": "5fad0ca8366afc59745cbfdc",
            "name": "A",
            "description": "Desc A",
            "treatment": "Treat A",
        },
        {
            "_id": "5fad0cb5366afc59745cbfdd",
            "name": "B",
            "description": "Desc B",
            "treatment": "Treat B",
        },
    ]
}
```