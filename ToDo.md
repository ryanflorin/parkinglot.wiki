Congestion
* Data Migration and VM Migration occurs over the network fabric.  To simulate how much network bandwidth is available at each level (cluster, group, region, datacenter), then a congestion model must be implemented.  The congestion model will handle keeping track of the network congestion at each link in the network.
    * The congestion model will need to be aware of all jobs that are migrating data or virtual machines.  
    * The congestion model will need to be aware of all cars where data is being migrated from/to and cars where VMs are being migrated from/to.
    * The congestion model will need to calculate the bandwidth of each link in the network.  See [[Network Structure]] for specific details of the network.
    * The bandwidth of each level will be configurable.
    * Statistics on the level of congestion at a certain point in time should be recorded.  A configuration should be able to turn this particular statistic on/off.  It is expected that this will create a lot of data and will slow down the model.
    * Statistics on the average congestion for each link should be available after the simulation is complete.

Statistics
* The statistics Model will handle all statistics.  It should include methods for logging certain activities which can be outputted at the end.  Statistics to include are number of completed jobs, average network utilization, number failed jobs, number of VM Migrations, etc.

Data Migration
* Data is generated as a result of jobs being processed.  The data must be migrated after the job processing step.  
    * Data is migrated to a set of vehicles called the data migration set.
    * The number of vehicles in the job's data migration set is configurable.
    * When a vehicle leaves the network, it must be removed from the job's data migration set.
    * The amount of data to be migrated is a random variable.

VMMigration
* a VM can be migrated when the vehicle will be leaving soon.  The VM can not be restarted unless the VM completes migration and the host machine has the proper data.

After VM Migration, what is the next step?
* When VM Migration is complete a few things needs to occur.  First, we need to verify it has the correct data.  Second, it needs to determine if it should be backing up or processing.

Job Splitting
* We are looking to simulation Map/Reduce jobs.  Even though there are 2 main steps, we can further split a Map job into separate pieces.  If splitting the job into x pieces, then after the first piece is processed, then 1/x of the data will be backed up.  Then after the second piece is processed, the next 1/x part of the data will be backed up.  This continues until the job is completely processed.  After VM Migration, the job can be restarted at "piece" n if all of the first n pieces of that job are backed up and the VM is completely migrated.

Initialization
* At start the parking lot is initilized poorly.  We need a more realistic parking lot to start with.

Scaling
* Currently the code has been tested with a very small limited size data.  The parking lot should be increased slowly and tested for functionality.

"Airport" distribution
* In the original code set, the car arrival and departures were set from an "airport" arrival file.  This distribution should be coded and made available in the CarResidencyArrival and Departure.

Job Queue
* When all the vehicles are assigned a job, then the job is assigned to a jobQueue.  Currently this jobQueue is a "coffin" for new jobs.  Instead, a job should be assigned from the queue if a car becomes available.  The statistics Model should report on the average length of the Queue, and should include this time in the job's "Total completion time" statistic.

Use x% of vehicles
* There should be a configurable value to set the percentage of vehicles that may be assigned a job in a single cluster.  
    * It is expected that 100% vehicle utilization will result in VM Migration failing and a cause for network congestion and a reduction in completed job.
    * Of course in a 0% vehicles utilization, no jobs will complete.
    * It is expected that there is a value where that maximized the number of completed jobs.


Handle different time steps
* Any place where there is logic that uses the time, or time step, the timeModel should be used to get that time step.  The timestep will allow the simualtion to run at different time increments.

Makefile
* Currently the Makefile is simple, and the headers and class files are all included in main.cpp.  This can be changed to have them all linked from the makefile.  I prefer this option as it is more standard.

JobMap -optimize
* review the jobmap and optimize.  Does it make sense to keep this a Map, or will a list work better?  Does it makes sense to split the VMMigration/DataMigration/Processing jobs into their own list?

CarMap -optimize
* Does it makes sense to keep this a Map, or will a list work better?

Clear Out Trace Logging Code
* There is some initial test logging that will be added (and has been added).  Perhaps we keep this as "*trace <<" and leave it in there.

Clean Jobs Object
* The Job object still has some code from the initial code base.  This needs to be cleaned.

Clean Cars Object
* The Car object still has some code from the initial code base.  This needs to be cleaned.

