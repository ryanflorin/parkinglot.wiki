Welcome to the parkinglot wiki!


Current Status
* Vehicles can arrive and depart.
** When departing, no statistics are yet saved.
* Jobs are assigned to vehicles and can complete.
** It is unknown what will happen if a vehicle leaves for a job is complete.
* Parking lot is initialized poorly
* Distribution models are not developed yet

ToDos (For Intrusive changes Part III)
* Test cars entering and leaving
* Test Jobs 
* Add Data "Backing up"
* Add VM Migration
* Reintegrate Congestion Model
* Fix naming of class methods - I couldn't decide on camelCase or PascalCase.  I'll go back and update them all to PascalCase for class methods and variables, and camelCase for local variables.
* Consider changing the Job and car maps to lists, the Map access functionality isn't used very much.  

Intrusive changes Part II
* added job pointer to Car object, and car pointer to Job object
** This was done because keeping track of the job_number in the car object and the car_number in the job object was becoming a pain.
* continue rearranging the program guts.

Intrusive changes part I
* rearranged much of the program guts to move the logic out of the main() function and into model classes
* removed the spot_location object.  The spot location is saved in the car Object, and the spot details can be determined quickly using the spot number.
