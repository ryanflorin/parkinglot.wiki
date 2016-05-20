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
* Jobs are assigned to vehicles in "Single Task" Jobs.  First the job will Process, then data will be migrated.  
    * Once the processing is complete, then data migration will begin.
* Data Migration has been added
    * The Data Migration Set (the set of vehicles data is migration to) is currently randomly selected.
    * Configuration.NumberOfDataBackupsRequired is used to determine how many vehicles to migrate data to.
    * If not enough vehicles exist to migration to, then data migration will only occur on available vehicles.
    * If a vehicle leaves while in another vehicles Data Migration Set, then no attempt will be made to replace this vehicle in the migration set.
         * A vehicle leaving while data is being migrated TO it needs to be tested.
    * Once data migration is complete, the data is removed from the vehicle.  This is because the job is completed immediately after data migration.  The Development Task "Job Splitting" will cover this.
* VM Migration has been added
    * congestion is not yet considered
    * VM Migration starts when the host vehicle comes within Configuration.VMMigrationOffset time units from leaving.
    * VM Migration is currently random.  Once migrated, the job will start processing where it left off.
    * If the vehicle leaves while the VM is Migrating, the job will fail.
* Parking lot is initialized poorly
* Distribution models have been added
    * Car Arrivals
        * Poisson
        * Static
    * Car Departures
        * Exponential
        * Static
    * Job Arrival
        * Poisson
        * Static
    * Job VM Size
        * Normal
        * Static
    * Job Data Size
        * Normal
        * Static
    * Job Length
        * Normal
        * Static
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
