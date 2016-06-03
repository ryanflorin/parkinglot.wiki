Since there are a few scenarios that can occur with the interplay between Job Processing, Data Migration, VM Migration, vehicles coming and going, and the job being split into n tasks, this document was written to document how they should be handled.

Typical Path - No issues:

The job is assigned to a car A.  The job is split into 5 tasks, with each task comprising of two phases: processing and migration.  Processing for task 1 begins on car A and completes.  Three vehicles are chosen as the data migration set (car X, Y, and Z).  The data is then migrated to cars X, Y, and Z successfully.  Task 1 is now complete.  Task 2 starts on Car A.  Again the car starts processing and when complete beings data migration to cars X, Y, and Z.  Once complete, task 2 is complete.  Task 3, 4, and 5 all complete.   With the completion of task 5, the job is complete, and the vehicle is free to take on a new job.


Possile Issues Paths:
* Issue 1: Host leaves during Task 0 processing
* Issue 2: Host leaves during Task 0 data migration
* Issue 3: Host leaves during Task 1+ processing
* Issue 4: Host leaves during Task 1+ data migration
* Issue 5: Host leaves during VM Migration during Task 0
* Issue 6: Host leaves during VM Migration during Task 1+
* Issue 7: Data Migration Vehicle leaves during Task 0 processing
* Issue 8: Data Migration Vehicle leaves during Task 0 data migration
* Issue 9: Data Migration Vehicle leaves during Task 1+ processing
* Issue 10: Data Migration Vehicle leaves during Task 1+ data migration

In order to start the job on any vehicle, the following is needed:
 * The VM must be migrated to the vehicle.

If the job is to be restarted on a vehicle, the following is needed:
 * The VM must be migrated to the vehicle.
 * A migrated dataset must exist on the vehicle.

During VM Migration, a suitable vehicle must be chosen to migrate the job to.  The following details how this new vehicle is determined:
 * From the data migration set, mark the ones still in the parking lot.
 * If any are currently free (not assigned a VM), then from the list randomly choose one to migrate to.
 * If none are currently free, migrate the job to a suitable vehicle.  Once the VM Migration is complete, the new host must choose one from the data migration set to migrate the data from.  The vehicle with the data will migrate its data to the new host.  If this fails, no attempt will be made to retrieve the data from another vehicle (Statistics will be logged to see the result of this).  The job will restart new.
 * If no vehicles from the data migration set exist, then migrate to any suitable vehicle and restart the job.

If a vehicle from the data migration set leaves, make no attempt to replace it until the next data migration begins.  The reasoning for this is that the data migration set consists of three vehicles; what are the chances all three will leave before the next data migration?  I'm assuming that only the data from the last data migration set is needed to restart the job.