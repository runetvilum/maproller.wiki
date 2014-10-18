#Login
Beskrivelse | VERB | URL | Parameter
----|----|----|----
Login | POST | /api/signin | username, password
Check | GET | /api/session
Logud |DELETE | /api/session
#Organisation
Beskrivelse | VERB | URL | Parameter
----|----|----|----
Opret | POST | /api/organization | organization
Hent | GET | /api/organization/:id |
Opdater | PUT | /api/organization | doc
Slet | DELETE | /api/organization/:id |
#Bruger
Beskrivelse | VERB | URL | Parameter
----|----|----|----
Hent alle brugere i en organisation | GET | /api/users/:organization
Slet | DELETE | /api/user/:id
Hent bruger | GET | /api/user/:id
Opret | POST | /api/user | name, role
Opdater | PUT | /api/user | doc

#Verificer
Beskrivelse | VERB | URL | Parameter
----|----|----|----
Verificer bruger og skift password | POST | /api/verify/:code | password
Verificer bruger | GET | /api/verify/:code
