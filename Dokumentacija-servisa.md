## Oglasi

**Naslov:** Dohvat podataka o jednom oglasu  
**Opis:** Omogućen je prikaz podataka o oglasu na osnovu njegovog id-ja.  
**URL:** .../jobs/[job_id]  
**Metoda:** GET  
**URL parametri:** [job_id]  
**Podaci:** -  
**Odgovor servisa:** Kod 200: {   
**Primjer poziva:** .../jobs/[job_id]  

## Categories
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

**Opis:** Kreiranje nove kategorije.  
**URL:** /kategorija  
**Metoda:** POST  
**URL parametri:** -  
**Podaci:**  
```javascript
{ "category" : { "name" : [string] } }
```  
**Odgovor servisa:**   
```json
{"id":5,"name":"elektrotehnika","created_at":"2015-03-23T13:27:45.540Z","updated_at":"2015-03-23T13:27:45.540Z"}
```  

PUT kategorija  (localhost:3000/categories/6)
saljem: { "category" : { "name" : "informatika" }}
dobivam: status 200
{
    "id": 6,
    "name": "informatika",
    "created_at": "2015-03-23T19:23:46.493Z",
    "updated_at": "2015-03-23T19:23:59.993Z"
}

DELETE kategorija (localhost:3000/categories/6)
dobivam: status 204
-------------------------------------------------------------------------------------------------
Lokacija
-------------------------------------------------------------------------------------------------
GET lokacija
{"id":1,"city":"Sarajevo","created_at":"2015-03-23T13:19:35.312Z","updated_at":"2015-03-23T13:19:35.312Z"}

POST lokacija
saljem: { "location" : { "city" : "Zenica" }}
dobivam: {"id":2,"city":"Zenica","created_at":"2015-03-23T13:21:10.737Z","updated_at":"2015-03-23T13:21:10.737Z"}

PUT lokacije (localhost:3000/locations/3)
saljem: { "location" : { "city" : "Novo Sarajevo" }}
dobivam: 
{
    "id": 3,
    "city": "Novo Sarajevo",
    "created_at": "2015-03-23T19:25:30.203Z",
    "updated_at": "2015-03-23T19:25:51.755Z"
}

DELETE lokacije (localhost:3000/locations/5)
dobivam: 204
-------------------------------------------------------------------------------------------------
Users
-------------------------------------------------------------------------------------------------
GET users
{"user":{"id":1,"username":"faris","email":"cakaric","role":1,"active":1,"created_at":"2015-03-23T13:33:28.362Z","updated_at":"2015-03-23T13:33:28.362Z"}}

POST users
saljem: {"user":{"username" : "faris", "email" : "cakaric" , "role":1, "active":1}}
dobivam: {
    "id": 11,
    "username": "faris",
    "email": "cakaric",
    "role": 1,
    "active": 1,
    "created_at": "2015-03-23T14:48:17.762Z",
    "updated_at": "2015-03-23T14:48:17.762Z"
}

PUT users (localhost:3000/users/1)
saljem:
{
    "username": "Mirza",
    "email": "Cakaric",
    "role": 1,
    "active": 1
}
dobivam: status 200
{
    "id": 1,
    "username": "Mirza",
    "email": "Cakaric",
    "role": 1,
    "active": 1,
    "created_at": "2015-03-23T20:30:00.759Z",
    "updated_at": "2015-03-23T20:43:18.807Z"
}
DELETE users (localhost:3000/users/12)
dobivam: status 204
-------------------------------------------------------------------------------------------------
Companies
-------------------------------------------------------------------------------------------------
GET companies
{"id":1,"user_id":1,"name":"ETF","location_id":1,"description":"Opis.","web":"www.etf.ba","phone":"061917190","created_at":"2015-03-23T13:46:18.376Z","updated_at":"2015-03-23T13:46:18.376Z"}

POST companies
saljem: {"company":{"user_id" : 1, "name" : "ETF" , "location_id":1, "description":"Opis.", "web":"www.etf.ba", "phone":"061917190"}}
dobivam: status 201 {"id":3,"user_id":1,"name":"ETF","location_id":1,"description":"Opis.","web":"www.etf.ba","phone":"061917190","created_at":"2015-03-23T13:47:03.364Z","updated_at":"2015-03-23T13:47:03.364Z"}

PUT companies (localhost:3000/companies/4)
saljem:{"company":{"user_id" : 1, "name" : "API" , "location_id":1, "description":"Opis.", "web":"www.etf.ba", "phone":"061917190"}}
dobivam: status 200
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

DELETE companies
dobivma: status 204
-------------------------------------------------------------------------------------------------
Jobs
-------------------------------------------------------------------------------------------------
GET jobs (localhost:3000/jobs/2)
dobivam: 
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

POST jobs
saljem:
{
    "category_id": 1,
    "company_id": 1,
    "description": "drugi posao",
    "location_id": 1,
    "duration": "2015-05-23T14:52:56.470Z"
}
dobivam: status 201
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

PUT jobs (localhost:3000/jobs/2)
saljem: 
{
    "category_id": 1,
    "company_id": 1,
    "description": "Opis drugog posla",
    "location_id": 1,
    "duration": "2015-05-23T14:52:56.470Z"
}
dobivam: status 200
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

DELETE job (localhost:3000/jobs/2)
dobivam: 204
-------------------------------------------------------------------------------------------------
Student
-------------------------------------------------------------------------------------------------
GET student (localhost:3000/students/5)
dobivam: 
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

POST student:
saljem: {"student":{"name" : "faris", "surname" : "cakaric" , "location_id":1, "university":"unsa", "faculty":"etf", "cv":"proba", "user_id":1}}
dobivam: status 201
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

PUT studnet (localhost:3000/students/5)
saljem: {"student":{"name" : "faris", "surname" : "cakaric" , "location_id":1, "university":"unsa", "faculty":"ETF", "cv":"proba", "user_id":3}}
dobivam:
{
    "id": 5,
    "name": "faris",
    "surname": "cakaric",
    "location_id": 1,
    "university": "unsa",
    "faculty": "ETF",
    "cv": "proba",
    "user_id": 3,
    "created_at": "2015-03-23T20:50:42.880Z",
    "updated_at": "2015-03-23T20:55:07.988Z"
}

DELETE student (localhost:3000/students/6)
dobivam: status 204
-------------------------------------------------------------------------------------------------
Registration
-------------------------------------------------------------------------------------------------
GET registration
dobivam: status 200
{
    "id": 1,
    "job_id": 1,
    "student_id": 2,
    "time": "2015-03-23T13:19:35.312Z",
    "active": 1,
    "created_at": "2015-03-23T18:58:22.692Z",
    "updated_at": "2015-03-23T18:58:22.692Z"
}

POST registration
saljem: {"registration":{"job_id" : 1, "student_id" : 2 , "time":"2015-03-23T13:19:35.312Z", "active":1}}
dobivam: status 201
{
    "id": 1,
    "job_id": 1,
    "student_id": 2,
    "time": "2015-03-23T13:19:35.312Z",
    "active": 1,
    "created_at": "2015-03-23T18:58:22.692Z",
    "updated_at": "2015-03-23T18:58:22.692Z"
} 

PUT registration (localhost:3000/registrations/1)
saljem: {"registration":{"job_id" : 1, "student_id" : 2 , "time":"2014-03-23T13:19:35.312Z", "active":0}}
dobivam: status 200
{
    "id": 1,
    "job_id": 1,
    "student_id": 2,
    "time": "2014-03-23T13:19:35.312Z",
    "active": 0,
    "created_at": "2015-03-23T18:58:22.692Z",
    "updated_at": "2015-03-23T19:02:16.393Z"
}

DELETE registration (localhost:3000/registrations/3)
dobivam: status 204, a u slucaju greske 404
