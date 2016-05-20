#Congestion

##The basics
The following description the Congestion Model (found in NetworkModel)

There are three phases to this model
1. Initialize Phase
2. Reserve Phase
  * The data and vm migration jobs will all be looped through and will reserve a "piece" of the network bandwidth
3. Allocation Phase
  * Once the reserve phase is complete, the networkmodel will need to determine how much bandwidth to allocate to each job.  Then the allocate phase will update the job with the amount of bandwidth it gets.

Phase 2 and 3 will run at each time increment.


Initialize()
* this should setup the configuration values within the model

ReserveBandwidth(MigrationJob* migrationJob)
* This will be called at each time step by every data and vm migration.  
* The model should save these MigrationJobs in some private data structure to be used later in the allocate step.

__Allocate()
* This method will be used to determine how much bandwidth to allocate to each job.  Allocate will only run once all the jobs data and VM migrations have run the ReserveBandwidth.
* This method will call into updateCongestionData

__updateCongestionData()
* This will update the congestion data for the current time period.  
* I have the lastCongestionDataUpdate flag in there to help protect against trying to run twice for the same time.
* The method will need to loop through each of the data and VM migrations that are being sent in the network.  These data and VM migrations will be "told" to the networkmodel at each time step by using the ReserveBandwidth method.   
* The method will need to determine the route the data or VM migration will take through the network and allocate a fair amount of bandwidth to each message sent in the network.
* VM migrations may be given special treatment so they have priority in the network
* The method will need to ensure the total bandwidth for each data or VM migration does not exceed to bandwidth at the cluster, region, and group level.


##Example

Suppose there are three data migrations:
* Car A in Cluster 1, Group 1, Region 1 is migrating data to Car B in Cluster 1, Group 1, Region 1
* Car C in Cluster 1, Group 1, Region 1 is migration data to Car D in Cluster 2, Group 1, Region 1
* Car E in Cluster 10, Group 5, Region 2 is is migrating data to Car F in Cluster 1, Group 1, Region 1


The data from Car A to Car B will be sent from Car A, to the Access Point in Cluster 1, then to Car B.  Essentially this  will account for 2 parts of the bandwidth in the Access Point for Cluster 1.

The data from Car C to Car D will be sent from Car C, to the Access Point in Cluster 1, then to the router in Group 1, then to the Access Point in Cluster 2, then to Car D.  This will account for:
* 1 part of the bandwidth in the Access Point for Cluster 1
* 1 part of the bandwidth in the Router for Group 1, and
* 1 part of the bandwidth in the Access Point for Cluster 2

The data from Car E to Car F will be sent from Car E, to the Access Point in Cluster 10, then to the router in Group 5, to the Router in Region 2, to the main datacenter router, down to the router in Region 1, to the router in group 1, to the Access Point in Cluster 1, finally to Car E.  This will account for:
* 1 part of the bandwidth in the Access Point for Cluster 10
* 1 part of the bandwidth in the Router for Group 5,
* 1 part of the bandwidth in the Router for Region 2,
* 1 part of the bandwidth in the Router in the DataCenter,
* 1 part of the bandwidth in the Router for Region 1
* 1 part of the bandwidth in the Router for Group 1, and
* 1 part of the bandwidth in the Access Point for Cluster 1


In all, there are 4 data "packets" being passed through the Access Point in Cluster 1.  The bandwidth for each data "packet" would be 1/4 * the cluster bandwidth.  

The difficulty is when there are a lot of "packets" being sent in the network.  For example the "packet" from Car C to Car D may see its bandwidth available in Cluster 1 is more than in Cluster 2.  In this case it needs to take the minimum bandwidth for each of the steps in the route.