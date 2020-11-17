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
- Endpoint : `/api/diseases/{disease_id}`
- HTTP Method : `GET`
- Request Header :
	- Accept : `application/json`
- Path Variable :
	- `disease_id` : string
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
	- `disease_id` : string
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
	- `disease_id` : string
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

# Doctor API

## Get All Doctors
- Endpoint : `/api/doctors`
- HTTP Method : `GET`
- Request Header :
	- Accept : `application/json`
- Response Body (Success) :
```
{
    "status": "success",
    "message": "Doctors Fetched",
    "data": [
        {
            "_id": "5fad0ca8366afc59745cbfdc",
            "name": "Doctor A",
            "description": "Desc A",
            "address": "Address A",
            "schedules": ["09:00", "10:00", "11:00"],
        },
        {
            "_id": "5fad0cb5366afc59745cbfdd",
            "name": "Doctor B",
            "description": "Desc B",
            "address": "Address B",
            "schedules": ["09:00", "10:00", "11:00"],
        },
    ]
}
```

## Get Doctor by Id
- Endpoint : `/api/doctors/{doctor_id}`
- HTTP Method : `GET`
- Request Header :
	- Accept : `application/json`
- Path Variable :
	- `doctor_id` : string
- Response Body (Success) :
```
{
    "status": "success",
    "message": "Doctor Details",
    "data": {
        "_id": "5fad0ca8366afc59745cbfdc",
        "name": "Doctor A",
        "description": "Desc A",
        "address": "Address A",
        "schedules": ["09:00", "10:00", "11:00"],
    }
}
```

## Post Doctor
- Endpoint : `/api/doctors`
- HTTP Method : `POST`
- Request Header :
	- Accept : `application/json`
- Request Body : (all fields are required)
```
{
	"name": "Doctor A",
	"description": "Desc A",
        "address": "Address A",
        "schedules": ["09:00", "10:00", "11:00"],
}
```
- Response Body (Success) :
```
{
    "status": "success",
    "message": "New doctor Added!",
    "data": {
        "_id": "5fad0ca8366afc59745cbfdc",
        "name": "Doctor A",
        "description": "Desc A",
        "address": "Address A",
        "schedules": ["09:00", "10:00", "11:00"],
    }
}
```

## Update Doctor
- Endpoint : `/api/doctors/{doctor_id}`
- HTTP Method : `PUT`
- Request Header :
	- Accept : `application/json`
- Path Variable :
	- `doctor_id` : string
- Request Body : (all fields are optional)
```
{
	"name": "Doctor A",
	"description": "Desc A",
        "address": "Address A",
        "schedules": ["09:00", "10:00", "11:00"],
}
```
- Response Body (Success) :
```
{
    "status": "success",
    "message": "Doctor Updated Successfully",
    "data": {
        "_id": "5fad0ca8366afc59745cbfdc",
        "name": "Doctor A",
        "address": "Address A",
        "schedules": ["09:00", "10:00", "11:00"],
    }
}
```

## Delete Doctor
- Endpoint : `/api/doctors/{doctor_id}`
- HTTP Method : `DELETE`
- Request Header :
	- Accept : `application/json`
- Path Variable :
	- `doctor_id` : string
- Response Body (Success) :
```
{
    "status": "success",
    "message": "Doctor Deleted",
}
```

## Get All Available Doctors by Date
- Endpoint : `/api/doctors/available`
- HTTP Method : `GET`
- Request Header :
	- Accept : `application/json`
- Request Parameters : (required)
	- `date` : string (ex: `2020-11-18`)
- Response Body (Success) :
```
{
    "status": "success",
    "message": "Available Doctor Schedules",
    "data": [
        {
            "_id": "5fad0ca8366afc59745cbfdc",
            "name": "Doctor A",
            "description": "Desc A",
            "address": "Address A",
            "schedules": ["09:00", "10:00", "11:00"],
        },
        {
            "_id": "5fad0cb5366afc59745cbfdd",
            "name": "Doctor B",
            "description": "Desc B",
            "address": "Address B",
            "schedules": ["09:00", "10:00", "11:00"],
        },
    ]
}
```

# Reservation API

## Post Reservation
- Endpoint : `/api/reservations`
- HTTP Method : `POST`
- Request Header :
	- Accept : `application/json`
- Request Body : (all fields are required)
```
{
	"name": "Ibu A",
	"user_id": "1234567890",
        "doctor_id": "5fad0ca8366afc59745cbfdc",
        "datetime": "2020-11-18T10:00:00.000Z",     // means that reservation take on Nov 18, 2020 at 10.00am
}
```
- Response Body (Success) :
```
{
    "status": "success",
    "message": "New Reservation Added!",
    "data": {
        "_id": "5fad0ca8366afc59745cbfdc",
	"name": "Ibu A",
	"user_id": "1234567890",
        "doctor_id": "5fad0ca8366afc59745cbfdc",
        "datetime": "2020-11-18T10:00:00.000Z",
    }
}
```

## Get Reservation by User Id or Date
- Endpoint : `/api/reservations`
- HTTP Method : `GET`
- Request Header :
	- Accept : `application/json`
- Request Parameters : (must choose one only)
	- `user_id` : string (ex: `12345`)
	- `date` : string (ex: `2020-11-18`)
- Response Body (Success) :
```
{
    "status": "success",
    "message": "Search reservations result",
    "data": [
        {
            "_id": "5fad0ca8366afc59745cbfdc",
            "name": "Ibu A",
	    "user_id": "1234567890",
            "doctor_id": "5fad0ca8366afc59745cbfdc",
            "datetime": "2020-11-18T10:00:00.000Z",
        },
        {
            "_id": "5fad0cb5366afc59745cbfdd",
            "name": "Ibu A",
	    "user_id": "1234567890",
            "doctor_id": "5fad0ca8366afc59745cbfdc",
            "datetime": "2020-11-18T11:00:00.000Z",
        },
    ]
}
```