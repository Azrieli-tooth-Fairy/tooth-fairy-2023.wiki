<img width="594" alt="image" src="https://github.com/Azrieli-tooth-Fairy/tooth-fairy-2023/assets/127761096/1c6a534e-3ff8-454e-ab42-49970d204c56">

In this use case diagram, we have demonstrated how this will work and how the players in our system are.
In addition, we have built a use case template that shows the flow of 3 actions we are developing in the system. 

### Use Case Template – Raz Rozner, Daniel Yeshanov Lior Zadah


# Name:
Management of clinics
## Description: 
there are 3 types of clinics; Sunday clinics, 1st aid, and Hospital triage. And we need to fix each clinic their Doctor and Student. The data will save in the DB.

## Actors: 
Job owner, DB.

## Pre-conditions: 
The Doctors and students need to submit shift constraints.

## Basic flow: 
•	Doctors and students are logging in to the system. 
•	Doctors and students submit shift constraints.
•	Job owners fix the shifts according to what they ask for.
•	Job owners publish the shifts.
•	Doctors and students enter the website and see the shifts. 

## Exception flow:
•	Doctors and students submit shift constraints.
•	The job owner tried to fix the shifts, but the system wasn’t updated and it’s on the last week.

## Final conditional: 
the shifts are published.

# Name: 
Making an appointment for the patients.

## Description: 
there will be a page with all the available appointments for the specific clinics the user need. The social worker will save the appointment for the patient by his ID number, and the Job owner will get the application and will approve it if possible.  

## Actors: 
job owner, DB, and social worker.

## Pre-conditions: 
the social worker knows which clinic the patient needs and his ID, and available time in the right clinic.

## Basic flow: 
•	The social worker logged in to the system.
•	Then he chose the right clinic by the patient’s needs and chose an available appointment.
•	Job owners see the application and approve it if it’s possible. 

## Alternative flow: 
•	The social worker logged in to the system.
•	if there is no available time, the number of the clinic manager will appear on the screen so the social worker can call him to see If the patient can get in if it's urgent.

## Exception flow:
•	if the social worker is not registered to the system, he can't get into the system and see the available time.

## Final conditional: 
the patient gets his appointment and the list of appointments updated


# Name: 
see the progress of the patient.

## Description: 
Job owners, doctors, and social workers could see the progress of the patient with his dental care.

## Actors: 
Job owners, doctors, and social workers.

## Pre-conditions: 
all actors are registered to the system and the patient did at least one care.

## Basic flow: 
•	appointments were scheduled for the patient, and he arrived.
•	After the appointment the doctor writes what happened on that day with the date of this day.
•	Other actors can see the patient's status with other appointments the patient needs to finish his treatment.

## Alternative flow: 

## Exception flow:
•	The actor what’s to see the patient history in the clinics, but because he didn’t have his first care yet, the page is empty.
•	After the first care the Doctor will write the appointment details.

## Final conditional: 
the patient arrived at his appointments, and each actor could see his history and the further care he needs.

