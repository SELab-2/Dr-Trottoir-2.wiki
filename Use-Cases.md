# Use cases
All the use cases are listed here. We first list them here and you can find beneath them.

## All Use cases

**User Management**
* create student/superstudent (admin) 
* remove student/superstudent (admin) 
* change info/role of student/superstudent (admin) 
* change profile information (self-initiated) 

**Routes**
* create route (admin) 
* change route (admin)

**Route that is completed by the assigned student**
* add start/stop pictures
* add extra info to location

**Planning**


**buildings**
* add building
* remove building
* add a building to a specific route

## Details use cases

| Title                                  | create student/superstudent (admin)                                                                                                                                                                                                                                                   |
|:---------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Description                            | A new student must be created in the system.                                                                                                                                                                                                                         |
| Pre-conditions                         | The administrator is logged in.                                                                                                                                                                                                                                                      |
| Post-conditions                        | A new student has been added.                                                                                                                                                                                                                                                  |
| actors                                 | Administrator                                                                                                                                                                                                                                                                     |
| Normal flow                            | 1. Administrator chooses to create new user <br> 2. Admin fills in info of new user <br> 3. Admin confirms user creation <br> 4. System creates new user <br> 5. System creates a automatic message to the new user with an automatically generated password |
| Alternative flow                       | Administrator does not confirm user creation: <br> 1. This will be aborted and returned to the previous screen.                                                                                                                                                         |

| Title                            | Delete student (Admin initiated)                                                                                                                                                                                          |
|----------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Description                      | A student no longer works for the company and will be removed.                                                                                                                                                            |
| Preconditions                    | The administrator is logged in and the student exists in the system.                                                                                                                                                      |
| Post conditions                  | The student has been completely removed from the system.                                                                                                                                                                  |
| Actors                           | Administrator                                                                                                                                                                                                             |
| Description of the steps         | Administrator designates the assistant to be removed Admin clicks delete button System asks for confirmation Admin confirms System removes student System sends message to student that his account has been deactivated. |
| Description of alternative flows | Administrator does not confirm user creation: This is aborted and returned to the previous screen.                                                                                                                        |

| Title                            | Change rights/info of user (admin initiated)                                      |
|----------------------------------|-----------------------------------------------------------------------------------|
| Description                      | Info of a student can be modified by the admin. This can also be the user's role. |
| Preconditions                    | The administrator is logged in and the user exists in the system.                 |
| Post conditions                  | User info updated                                                                 |
| Actors                           | Administrator                                                                     |
| Description of the steps         | Trivial                                                                           |
| Description of alternative flows | Trivial                                                                           |

| Title                            | Change rights/info of user (admin initiated)                                      |
|----------------------------------|-----------------------------------------------------------------------------------|
| Description                      | Info of a student can be modified by the admin. This can also be the user's role. |
| Preconditions                    | The administrator is logged in and the user exists in the system.                 |
| Post conditions                  | User info updated                                                                 |
| Actors                           | Administrator                                                                     |
| Description of the steps         | Trivial                                                                           |
| Description of alternative flows | Trivial                                                                           |

| Title                            | Change rights/info of user (admin initiated)                                      |
|----------------------------------|-----------------------------------------------------------------------------------|
| Description                      | Info of a student can be modified by the admin. This can also be the user's role. |
| Preconditions                    | The administrator is logged in and the user exists in the system.                 |
| Post conditions                  | User info updated                                                                 |
| Actors                           | Administrator                                                                     |
| Description of the steps         | Trivial                                                                           |
| Description of alternative flows | Trivial                                                                           |

| Title                            | Adjust the rounds                                                              |
|----------------------------------|--------------------------------------------------------------------------------|
| Description                      | A round should also be customisable so that buildings can be added or removed. |
| Preconditions                    | This round consists                                                            |
| Post conditions                  | Custom round                                                                   |
| Actors                           | Administrator                                                                  |
| Description of the steps         | Trivial                                                                        |
| Description of alternative flows | Trivial                                                                        |

| Title                            | Add building to a round (admin initiated)        |
|----------------------------------|--------------------------------------------------|
| Description                      | A specific building is assigned to a round.      |
| Preconditions                    | The building is already present in the database. |
| Post conditions                  | Building has been added to the round             |
| Actors                           | Administrator                                    |
| Description of the steps         | Trivial                                          |
| Description of alternative flows | Trivial                                          |

| Title                            | Add start/stop photos                                                                                                     |
|----------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Description                      | When the student arrives at one building, he should take some pictures. These should be added to the corresponding round. |
| Preconditions                    | The building where the photos should be added is the currently active building                                            |
| Post conditions                  | Photos have been added to the building in this round.                                                                     |
| Actors                           | The student                                                                                                               |
| Description of the steps         | Student tries to add photos in the right place System adds the photos                                                     |
| Description of alternative flows | Photo upload fails: Photos are not uploaded and this will have to be done again                                           |

| Title                            | Add additional info to the building        |
|----------------------------------|--------------------------------------------|
| Description                      | Additional info can be added to a building |
| Preconditions                    | Idem photos                                |
| Post conditions                  | Idem photos                                |
| Actors                           | Idem photos                                |
| Description of the steps         | Idem photos                                |
| Description of alternative flows | Idem photos                                |

| Title                            | Add building (admin initiated)                                                                                 |
|----------------------------------|----------------------------------------------------------------------------------------------------------------|
| Description                      | A new building is added in the database                                                                        |
| Preconditions                    | The building is not yet in the database                                                                        |
| Post conditions                  | The building has been added to the database                                                                    |
| Actors                           | The administrator                                                                                              |
| Description of the steps         | Form for building is completed by administrator Form is proposed to system to add System adds the building     |
| Description of alternative flows | The form is filled in incorrectly and returns an error: Return to the fill-in page of the form half-completed. |

| Title                            | Delete building (admin initiated)                                                                                                        |
|----------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| Description                      | A building that is no longer used is removed.                                                                                            |
| Preconditions                    | Building must be present in the database                                                                                                 |
| Post conditions                  | Building is no longer in the database                                                                                                    |
| Actors                           | Administrator                                                                                                                            |
| Description of the steps         | Administrator tries to remove building Administrator must confirm if he really wants to remove this building System removes the building |
| Description of alternative flows | Administrator does not confirm. Return to the previous page                                                                              |
