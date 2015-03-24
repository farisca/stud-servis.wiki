## Companies
***
**Opis:** Prikaz podataka o poslodavcu na osnovu id-ja.  
**URL:** /companies/[company_id]  
**Metoda:** GET  
**URL parametri:**  [company_id]  
**Podaci:** -  
**Odgovor servisa:** CODE 200
```json
{
  "id": [integer],
  "user_id": [integer],
  "name": [string],
  "location_id": [integer],
  "description": [string],
  "web": [string],
  "phone": [string],
  "created_at": [datetime],
  "updated_at": [datetime]
}
```
***
**Opis:** Kreiranje novog poslodavca.  
**URL:** /companies  
**Metoda:** POST  
**URL parametri:** -  
**Podaci:**  
saljem: 
```json
{
  "company": {
    "user_id" : [integer], 
    "name" : [string],
    "location_id": [integer], 
    "description": [string],
    "web": [string], 
    "phone": [string]
  }
}
```
**Odgovor servisa:** CODE 201
```json
{
  "id": [integer],
  "user_id": [integer],
  "name": [string],
  "location_id": [integer],
  "description": [string],
  "web": [string],
  "phone": [string],
  "created_at": [datetime],
  "updated_at": [datetime]
}
```
***
**Opis:** Izmjena poslodavca na osnovu njenog id-ja.  
**URL:** /companies/[company_id]  
**Metoda:** PUT  
**URL parametri:** [company_id]  
**Podaci:**
saljem:
```json
{
  "company": { 
    "user_id":  [integer], 
    "name": [string], 
    "location_id": [integer], 
    "description": [string], 
    "web": [string], 
    "phone": [string]
  }
}
```
**Odgovor servisa:** CODE 200
```json
{
  "id": [integer],
  "user_id": [integer],
  "name": [string],
  "location_id": [integer],
  "description": [string],
  "web": [string],
  "phone": [string],
  "created_at": [datetime],
  "updated_at": [datetime]
}
```
***
**Opis:** Brisanje poslodavaca na osnovu id-ja.  
**URL:** /companies/[company_id]  
**Metoda:** DELETE  
**URL parametri:** [company_id]  
**Podaci:** -  
**Odgovor servisa:** CODE 204
***
## Jobs
***
**Opis:** Prikaz podataka o oglasu na osnovu id-ja.  
**URL:** /jobs/[job_id]  
**Metoda:** GET  
**URL parametri:**  [job_id]  
**Podaci:** -  
**Odgovor servisa:** CODE 200
```json
{
  "id": [integer],
  "category_id": [integer],
  "company_id": [integer],
  "description": [string],
  "location_id": [integer],
  "duration": [datetime],
  "created_at": [datetime],
  "updated_at": [datetime]
}
```
***
**Opis:** Kreiranje novog oglasa.  
**URL:** /jobs  
**Metoda:** POST  
**URL parametri:** -  
**Podaci:**  
```json
{
  "category_id": [integer],
  "company_id": [integer],
  "description": "drugi posao",
  "location_id": [integer],
  "duration": [datetime]
}
```
**Odgovor servisa:** CODE 201
```json
{
  "id": [integer],
  "category_id": [integer],
  "company_id": [integer],
  "description": [string],
  "location_id": [integer],
  "duration": [datetime],
  "created_at": [datetime],
  "updated_at": [datetime]
}
```
***
**Opis:** Izmjena oglasa na osnovu nogovog id-ja.  
**URL:** /jobs/[job_id]  
**Metoda:** PUT  
**URL parametri:** [job_id]  
**Podaci:** 
```json
{
  "category_id": [integer],
  "company_id": [integer],
  "description": [string],
  "location_id": [integer],
  "duration": [datetime]
}
```
**Odgovor servisa:** CODE 200
```json
{
  "id": [integer],
  "category_id": [integer],
  "company_id": [integer],
  "description": [string],
  "location_id": [integer],
  "duration": [datetime],
  "created_at": [datetime],
  "updated_at": [datetime]
}
```
***
**Opis:** Brisanje oglasa na osnovu id-ja.  
**URL:** /jobs/[job_id]  
**Metoda:** DELETE  
**URL parametri:** [job_id]  
**Podaci:** -  
**Odgovor servisa:** CODE 204
***
## Students
***
**Opis:** Prikaz podataka o studentu na osnovu id-ja.  
**URL:** /students/[student_id]  
**Metoda:** GET  
**URL parametri:**  [student_id]  
**Podaci:** -  
**Odgovor servisa:** CODE 200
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
**Opis:** Kreiranje novog studenta.  
**URL:** /students  
**Metoda:** POST  
**URL parametri:** -  
**Podaci:**   
```json
{
  "student" : {
    "name" : [string], 
    "surname" : [string], 
    "location_id": [integer], 
    "university": [string], 
    "faculty": [string], 
    "cv": [string], 
    "user_id":[integer]
  }
}
```
**Odgovor servisa:** CODE 201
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
**Opis:** Izmjena podataka o studentu na osnovu njegovog id-ja.  
**URL:** /students/[student_id]  
**Metoda:** PUT  
**URL parametri:** [student_id]  
**Podaci:**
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
**Odgovor servisa:** CODE 200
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
**Opis:** Brisanje studenata na osnovu id-ja.  
**URL:** /students/[student_id]  
**Metoda:** DELETE  
**URL parametri:** [student_id]  
**Podaci:** -  
**Odgovor servisa:** CODE 204
***

## Categories
***
**Opis:** Prikaz podataka o kategoriji na osnovu id-ja.  
**URL:** /categories/[category_id]  
**Metoda:** GET  
**URL parametri:**  [category_id]  
**Podaci:** -  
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

**Opis:** Kreiranje nove kategorije.  
**URL:** /categories  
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
**URL:** /categories/[category_id]  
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
**URL:** /categories/[category_id]  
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
**Odgovor servisa:** CODE 201 
```json
{
  "id": [integer],
  "city": [string],
  "created_at": [datetime],
  "updated_at": [datetime]
}
```
***

**Opis:** Izmjena lokacije na osnovu njenog id-ja.  
**URL:** /locations/[location_id]  
**Metoda:** PUT  
**URL parametri:** [location_id]  
**Podaci:**
```json  
{
  "location": { 
    "city": [integer]
  }
}
```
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

**Opis:** Brisanje lokacije na osnovu id-ja.  
**URL:** /locations/[location_id]  
**Metoda:** DELETE  
**URL parametri:** -  
**Podaci:** -   
**Odgovor servisa:** CODE 204
***
## Users
***
**Opis:** Prikaz podataka o korisniku na osnovu id-ja.  
**URL:** /users/[user_id]  
**Metoda:** GET  
**URL parametri:**  [user_id]  
**Podaci:** -  
**Odgovor servisa:** CODE 200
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
**Opis:** Kreiranje novog korisnika.  
**URL:** /users  
**Metoda:** POST  
**URL parametri:** -  
**Podaci:**  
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
**Odgovor servisa:** CODE 201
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
**Opis:** Izmjena korisnika na osnovu njegovog id-ja.  
**URL:** /users/[user_id]  
**Metoda:** PUT  
**URL parametri:** [user_id]  
**Podaci:**
```json
{
  "username": [string],
  "email": [string],
  "role": [integer],
  "active": [integer]
}
```
**Odgovor servisa:** CODE 200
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
**Opis:** Brisanje korisnika na osnovu id-ja.  
**URL:** /users/[user_id]  
**Metoda:** DELETE  
**URL parametri:** [user_id]  
**Podaci:** -  
**Odgovor servisa:** CODE 204
***

## Registrations
***
**Opis:** Prikaz podataka o prijavama na poslove na osnovu id-ja.  
**URL:** /registrations/[registration_id]  
**Metoda:** GET  
**URL parametri:**  [registration_id]  
**Podaci:** -  
**Odgovor servisa:** CODE 200
```json
{
  "id": [integer],
  "job_id": [integer],
  "student_id": [integer],
  "time": [datetime],
  "active": [integer],
  "created_at": [datetime],
  "updated_at": [datetime]
}
```
***
**Opis:** Kreiranje nove prijave na posao.  
**URL:** /registrations  
**Metoda:** POST  
**URL parametri:** -  
**Podaci:**   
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
**Odgovor servisa:** CODE 201
```json
{
  "id": [integer],
  "job_id": [integer],
  "student_id": [integer],
  "time": [datetime],
  "active": [integer],
  "created_at": [datetime],
  "updated_at": [datetime]
} 
```
***
**Opis:** Izmjena prijave na oglas na osnovu njenog id-ja.  
**URL:** /registrations/[registration_id]  
**Metoda:** PUT  
**URL parametri:** [registration_id]  
**Podaci:**
```json
{
  "registration": {
    "job_id": [integer], 
    "student_id": [integer], 
    "time": [datetime], 
    "active": [integer]
  }
}
```
**Odgovor servisa:** CODE 200
```json
{
  "id": [integer],
  "job_id": [integer],
  "student_id": [integer],
  "time": [datetime],
  "active": [integer],
  "created_at": [datetime],
  "updated_at": [datetime]
}
```
***
**Opis:** Brisanje prijava na osnovu id-ja.  
**URL:** /registrations/[registration_id]  
**Metoda:** DELETE  
**URL parametri:** [registration_id]  
**Podaci:** -  
**Odgovor servisa:** CODE 204
