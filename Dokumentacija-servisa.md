## Categories
***
**Opis:** Prikaz podataka o kategoriji na osnovu id-ja.  
**URL:** /kategorija/[kategorija_id]  
**Metoda:** GET  
**URL parametri:**  [kategorija_id]  
**Podaci:** -  
**Odgovor servisa:** status 200
```json
{
  "id": [integer],
  "name": [string],
  "created_at": [datetime],
  "updated_at": [datetime]
}
```   

***

**Opis:** Kreiranje nove kategorije.  
**URL:** /kategorija  
**Metoda:** POST  
**URL parametri:** -  
**Podaci:**  
```javascript
{ 
  "category" : { 
    "name" : [string] 
  } 
}
```  
**Odgovor servisa:** CODE 201   
```json
{
  "id": [integer],
  "name": [string],
  "created_at": [datetime],
  "updated_at": [datetime]
}
```  
***

**Opis:** Izmjena kategorije na osnovu njenog id-ja.  
**URL:** /kategorija/[category_id]  
**Metoda:** PUT  
**URL parametri:** [category_id]  
**Podaci:**  
```json
{ 
  "category" : { 
    "name" : [string] 
  }
}
```
**Odgovor servisa:** CODE 200
```json
{
    "id": [integer],
    "name": [string],
    "created_at": [datetime],
    "updated_at": [datetime]
}
```
***

**Opis:** Brisanje kategorije na osnovu id-ja.  
**URL:** /kategorija/[category_id]  
**Metoda:** DELETE  
**URL parametri:** [category_id]  
**Podaci:** -  
**Odgovor servisa:** CODE 204  
***
## Locations
***
**Opis:** Dobavljanje podataka o lokaciji na osnovu id-ja.  
**URL:** /locations/[location_id]  
**Metoda:** GET  
**URL parametri:** [location_id]  
**Podaci:** -  
**Odgovor servisa:** CODE 200  
```json
{
  "id": [integer],
  "city": [string],
  "created_at": [datetime],
  "updated_at": [datetime]
}
```
***
**Opis:** Kreiranje nove lokacije.  
**URL:** /locations  
**Metoda:** POST  
**URL parametri:** -  
**Podaci:**  
```json
{ 
  "location" : { 
    "city" : [string]
  }
}
```
dobivam: 
```json
{
  "id": [integer],
  "city": [string],
  "created_at": [datetime],
  "updated_at": [datetime]
}
```
***

**Opis:** Kreiranje nove kategorije.  
**URL:** /kategorija  
**Metoda:** POST  
**URL parametri:** -  
**Podaci:**  

PUT lokacije (localhost:3000/locations/3)
saljem: { "location" : { "city" : "Novo Sarajevo" }}
dobivam: 
{
  "id": [integer],
  "city": [string],
  "created_at": [datetime],
  "updated_at": [datetime]
}
***

**Opis:** Brisanje lokacije na osnovu id-ja.  
**URL:** /locations/[location_id]  
**Metoda:** DELETE  
**URL parametri:** -  
**Podaci:** -   
**Odgovor servisa:** status 204
***
## Users
***
GET users
**Odgovor servisa:** status 200
```json
{
  "user" : { 
    "id": [integer],
    "username": [string],
    "email": [string],
    "role": [integer],
    "active": [integer],
    "created_at": [datetime],
    "updated_at": [datetime]
  }
}
```
***
POST users
saljem: 
```json
{
  "user" : {
    "username": [string], 
    "email": [string], 
    "role": [integer], 
    "active": [integer]
  }
}
```
**Odgovor servisa:** status 201
```json
{
    "id": [integer],
    "username": [string],
    "email": [string],
    "role": [integer],
    "active": [integer],
    "created_at": [datetime],
    "updated_at": [datetime]
}
```
***
PUT users (localhost:3000/users/1)
saljem:
```json
{
    "username": "Mirza",
    "email": "Cakaric",
    "role": 1,
    "active": 1
}
```
**Odgovor servisa:** status 200
```json
{
    "id": 1,
    "username": "Mirza",
    "email": "Cakaric",
    "role": 1,
    "active": 1,
    "created_at": "2015-03-23T20:30:00.759Z",
    "updated_at": "2015-03-23T20:43:18.807Z"
}
```
***
DELETE users (localhost:3000/users/12)
**Odgovor servisa:** status 204
***
## Companies
***
GET companies
**Odgovor servisa:** status 200
```json
{"id":1,"user_id":1,"name":"ETF","location_id":1,"description":"Opis.","web":"www.etf.ba","phone":"061917190","created_at":"2015-03-23T13:46:18.376Z","updated_at":"2015-03-23T13:46:18.376Z"}
```
***
POST companies
saljem: 
```json
{"company":{"user_id" : 1, "name" : "ETF" , "location_id":1, "description":"Opis.", "web":"www.etf.ba", "phone":"061917190"}}
```
**Odgovor servisa:** status 201
```json
{"id":3,"user_id":1,"name":"ETF","location_id":1,"description":"Opis.","web":"www.etf.ba","phone":"061917190","created_at":"2015-03-23T13:47:03.364Z","updated_at":"2015-03-23T13:47:03.364Z"}
```
***
PUT companies (localhost:3000/companies/4)
saljem:
```json
{"company":{"user_id" : 1, "name" : "API" , "location_id":1, "description":"Opis.", "web":"www.etf.ba", "phone":"061917190"}}
```
**Odgovor servisa:** status 200
```json
{
   "id": 4,
   "user_id": 1,
   "name": "API",
   "location_id": 1,
   "description": "Opis.",
   "web": "www.etf.ba",
   "phone": "061917190",
   "created_at": "2015-03-23T20:00:28.437Z",
   "updated_at": "2015-03-23T20:00:51.329Z"
}
```
***
DELETE companies
**Odgovor servisa:** status 204
***
## Jobs
***
GET jobs (localhost:3000/jobs/2)
**Odgovor servisa:** status 200
```json
{
   "id": 2,
   "category_id": 1,
   "company_id": 1,
   "description": "drugi posao",
   "location_id": 1,
   "duration": "2015-05-23T14:52:56.470Z",
   "created_at": "2015-03-23T20:31:19.738Z",
   "updated_at": "2015-03-23T20:31:19.738Z"
}
```
***
POST jobs
saljem:
```json
{
    "category_id": 1,
    "company_id": 1,
    "description": "drugi posao",
    "location_id": 1,
    "duration": "2015-05-23T14:52:56.470Z"
}
```
**Odgovor servisa:** status 201
```json
{
    "id": 3,
    "category_id": 1,
    "company_id": 1,
    "description": "drugi posao",
    "location_id": 1,
    "duration": "2015-05-23T14:52:56.470Z",
    "created_at": "2015-03-23T20:35:40.832Z",
    "updated_at": "2015-03-23T20:35:40.832Z"
}
```
***
PUT jobs (localhost:3000/jobs/2)
saljem: 
```json
{
    "category_id": 1,
    "company_id": 1,
    "description": "Opis drugog posla",
    "location_id": 1,
    "duration": "2015-05-23T14:52:56.470Z"
}
```
**Odgovor servisa:** status 200
```json
{
    "id": 2,
    "category_id": 1,
    "company_id": 1,
    "description": "Opis drugog posla",
    "location_id": 1,
    "duration": "2015-05-23T14:52:56.470Z",
    "created_at": "2015-03-23T20:31:19.738Z",
    "updated_at": "2015-03-23T20:32:22.411Z"
}
```
***
DELETE job (localhost:3000/jobs/2)
**Odgovor servisa:** status 204
***
## Students
***
GET student (localhost:3000/students/5)
**Odgovor servisa:** status 200
```json
{
    "id": 5,
    "name": "faris",
    "surname": "cakaric",
    "location_id": 1,
    "university": "unsa",
    "faculty": "etf",
    "cv": "proba",
    "user_id": 3,
    "created_at": "2015-03-23T20:50:42.880Z",
    "updated_at": "2015-03-23T20:50:42.880Z"
}
```
***
POST student:
saljem: 
```json
{"student":{"name" : "faris", "surname" : "cakaric" , "location_id":1, "university":"unsa", "faculty":"etf", "cv":"proba", "user_id":1}}
```
**Odgovor servisa:** status 201
```json
{
    "id": 5,
    "name": "faris",
    "surname": "cakaric",
    "location_id": 1,
    "university": "unsa",
    "faculty": "etf",
    "cv": "proba",
    "user_id": 3,
    "created_at": "2015-03-23T20:50:42.880Z",
    "updated_at": "2015-03-23T20:50:42.880Z"
}
```
***
PUT studnet (localhost:3000/students/5)
saljem: 
```json
{
  "student": { 
    "name" : [string], 
    "surname" : [string], 
    "location_id": [integer], 
    "university": [string], 
    "faculty": [string], 
    "cv": [string], 
    "user_id": [integer]
  }
}
```
**Odgovor servisa:** status 200
```json
{
    "id": [integer],
    "name": [string],
    "surname": [string],
    "location_id": [integer],
    "university": [string],
    "faculty": [string],
    "cv": [string],
    "user_id": [integer],
    "created_at": [datetime],
    "updated_at": [datetime]
}
```
***
DELETE student (localhost:3000/students/6)
**Odgovor servisa:** status 204
***
## Registrations
***
GET registration
**Odgovor servisa:** status 200
```json
{
  "id": 1,
  "job_id": 1,
  "student_id": 2,
  "time": [datetime],
  "active": 1,
  "created_at": [datetime],
  "updated_at": [datetime]
}
```
***
POST registration
saljem: 
```json
{
  "registration": {
    "job_id" : [integer],
    "student_id" : [integer], 
    "time":[datetime], 
    "active": [integer]
  }
}
```
**Odgovor servisa:** status 201
```json
{
  "id": 1,
  "job_id": 1,
  "student_id": 2,
  "time": [datetime],
  "active": 1,
  "created_at": [datetime],
  "updated_at": [datetime]
} 
```
***
PUT registration (localhost:3000/registrations/1)
saljem: 
```json
{"registration":{"job_id" : 1, "student_id" : 2 , "time":"2014-03-23T13:19:35.312Z", "active":0}}
```
**Odgovor servisa:** status 200
```json
{
  "id": 1,
  "job_id": 1,
  "student_id": 2,
  "time": [datetime],
  "active": 0,
  "created_at": [datetime],
  "updated_at": [datetime]
}
```
***
DELETE registration (localhost:3000/registrations/3)
**Odgovor servisa:** status 204
, a u slucaju greske 404
