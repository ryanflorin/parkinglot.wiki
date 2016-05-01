Main.cpp
* This holds the main simulation loop
* It will read in configuration data, initialize the parking lot, then start the time loop.
* Once the time loop is complete, it will print out some statistics

Car.hpp/cpp
* Car contains data about a vehicle
* A pointer to the job assigned to the car has been added.  This will be NULL unless there is a job assigned to the vehicle.
** As a result of this change, the job_number will not be kept and should be removed
* Many of the existing methods will be removed from this object and have already been included in the carModel.
* Think of Car as data only.  Any logic that needs to be applied to the Car will be in the CarModel

Job.hpp/cpp
* Job contains data about a job.
* A pointer to teh car assigned to the job has been added.
** As a result of this change, the car_umber will not be kept and should be removed
* JobStatus has been added.  This is an enumeration of the status of the job.  Options are Idle, Processing, VMMigratingAwayFrom, VMMigratingTo, VMMigrationComplete, DataMigrating, Complete.
**One possible issue is what happens when the VMMigrationComplete occurs, what will the next status be?  Should it be Processing, or DataMigrating.  The solution will most likely be 1. review the jobSizeLeftToProcess to determine the next status, or 2. keep track of a "After-migration" status to return to after VM Migration.  
**JobStatus can be moved to a method: getJobStatus() that will handle all the logic mentioned above to hide it from the programmer.
* Pointers for MigrateToCar and MigrateFromCar hold pointers to the car the job is migrating to, and the car the job is migrating from.   Note: that both will not be populated within the same job.  The "To" car will only have the from populated and vice versa.
* Pointers for MigrateToJob and MigrateFromJob hold pointers to the job being migrated to, and the job migrating from.  Again, both will not be populated within the same job for reasons similiar to above.


CarModel.hpp/cpp
* The Car class contains data,  The CarModel contains the datastructure and logic that operates on the Car.
* static std::map<int, Car*> carmap !?
**It is static so you can load up an instance of CarModel in any other class and access the same car data.  This removes the need for a Global "car" variable, or passing it into each method.
** It is a Map! the carmap is indexed by the parking lot space number.  So capmap[0] will be the car in the 0th spot in the parking lot.   carmap[72] will be the car in the 72nd spot in the parking lot.
** The value of the map is a Car*!  This means the map only holds a pointer to a car.  This is done because in some cases other Models may need to alter the car.  Suppose a job completes.   In the JobModel, we need the ability to change the Job in teh Car class without calling a method in the CarModel to specifically alter the Job.
* static std::list<int> emptySpaces
** This hold the list of emptySpaces.  It makes it easier to find a space to give to an arriving vehicle, or to quickly see that the parking lot is full.
* HandleIncomingVehicles
** This looks to see if there are any incoming vehicles (from CarResidencyDistributionModel) and handles them appropriately.  If spaces are available, teh car is added, if not, a "turned away" statistic is updated.
* HandleDepartingVehicles
** This runs the following two functions
** HandleVehiclesDepartingSOON()
*** This handles vehicles that will migrate
** HandleVehiclesDepartingNOW()
*** This handles vehicles that are leaving immediatly.   This means it will cancel the job and log the statistics properly.
* Hierarchy Information - previously this was part of the spot_location class, but it has been rolled up here and determined on the fly when needed.
** getClusterNumber()
** getRegionNumber()
** getGroupNumber()

JobModel.hpp/cpp
* The Job class contains data,  The JobModel contains the datastructure and logic that operates on the Job.
* static std::map<int, Job*> jobMap !?
**It is static so you can load up an instance of JobModel in any other class and access the same job data.  This removes the need for a Global "job" variable, or passing it into each method.
** It is a Map! the jobmap (and carmap for that sake) is indexed by the parking lot space number.  So jobmap[0] will be the job of the car in the 0th spot in the parking lot.   jobmap[72] will be the job of the car in the 72nd spot in the parking lot.
** The value of the map is a Job*!  This means the map only holds a pointer to a job.  This is done because in some cases other Models may need to alter the job.  Suppose a job completes.  We need the ability to complete the job and clear the job from the vehilce without running a method in the CarModel.
* static std::queue<Job*> jobQueue
** This hold a FIFO queue of any job that could not be assigned to a vehicle.   
**Currently this queue can be assigned to, but is not used.
* HandleJobProcessing
** For any jobs that are in status Processing, decrement the amount of time left to process the job.
* HandleJobDataMigration
** This will be used to handle Data jobMigration.
* HandleJobVMMigration
** This is used to handle VM migration
* HandleIncomingJobs
** This is used to assign new incoming jobs to the cars in teh parkinglot.
* HandleCompletedJobs
** I'm unsure still if this will be used, or will be handled elsewhere.

JobDistributionModel.hpp/cpp
* This class will react differently based on the configuration options.  
* DistributionFromFile
** I suggest this as an option in case we want to test using the input files.  
* Distribution (other options)
** Currently the model will return hard coded numbers, we will replace this with other distributions, like Poisson, Normal, Uniform, etc... 
** A suitable Math package and associated configuration options will need to be used to retrieve these values properly.
* The Next Arrival, JobLength, VMSize, and Amount of Data to Migrate are all values that will need to be randomly distributed for the Job.

CarResidencyDistributionModel
* This class will react differently based on the configuration options.
* DistributionFromFile
** I suggest this as an option in case we want to test using the input files.  
* Distribution (other options)
** Currently the model will return hard coded numbers, we will replace this with other distributions, like Poisson, Normal, Uniform, etc... 
** A suitable Math package and associated configuration options will need to be used to retrieve these values properly.
* The Next Arrival and Next Departure are the values that will need to be randomly distributed for the Car.

Random.hpp/cpp
* This class is used to retrieve the next random number.  This should only be used by the above Distribution Models.  
* I expect this class to set the random seed by some value that is inputted from the configuration.

spot_location.hpp/cpp
* This will be removed.  It is not being used.

StatisticsModel.hpp/cpp
* This has not been used heavily yet.  This will only static values for all the important statistics that are needed.

Configuration.hpp/cpp
* Any configurable value in the parkinglot should have a static variable in the configuration class.
* Note: this could really be renamed to configurationModel since it acts as the data and the model.
* It contains a method that allows for any of the options to be loaded from a config file.
* This config file will be the heart of how we alter our simulations.  We will run many simulations with different config files.  Each simulation will be different and it will not require us to re-compile between runs.

