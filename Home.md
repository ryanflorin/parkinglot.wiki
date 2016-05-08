Welcome to the parkinglot wiki!

[[How To Build | Building]]
<br/>
[[An Explanation of the Classes in the Code | Classes]]
<br/>
[[An Brief Explanation of Pointers | Pointers]]
<br/>
[[To Dos | ToDo]]

Current Status
* Vehicles can arrive and depart.
    * When departing, no statistics are yet saved.
* Jobs are assigned to vehicles and can complete.
* VM Migration has been added
    * congestion is not yet considered
    * there is no guarantee that the vehicle being migrated to will last any longer than the current vehicle.   This must be added.
* Parking lot is initialized poorly
* Distribution models have been added
* Three levels of logging have been added (info, debug, trace)

ToDos
* Add Data Migration.
* Reintegrate Congestion Model.
* integrate Statistics Model.
* Update distribution models.
* Fix the Initial setup of the parking lot.
* Fix naming of class methods - I couldn't decide on camelCase or PascalCase.  I'll go back and update them all to PascalCase for class methods and variables, and camelCase for local variables.
* Consider changing the Job and car maps to lists, the Map access functionality isn't used very much.  
* Create separate structures for jobs in different statuses.  This would make the job loops a little quicker.

Intrusive changes Part III
* Updated the job map to be a map<int, job*>.  Again, this was done because changes to the job were not being saved properly.
* Fixed a bug where the job assigned to a leaving car would not be removed properly.
* Started with the VM Migration.  It appears to be working properly; additional testing will be done.
    * The VM Migration does not adhere to any congestion model yet.

Intrusive changes Part II
* added job pointer to Car object, and car pointer to Job object
    * This was done because keeping track of the job_number in the car object and the car_number in the job object was becoming a pain.
* Updated the car map to be a map<int, car*>.   This was done because the changes made to the car were not being saved properly.
* continue rearranging the program guts.

Intrusive changes part I
* rearranged much of the program guts to move the logic out of the main() function and into model classes
* removed the spot_location object.  The spot location is saved in the car Object, and the spot details can be determined quickly using the spot number.
