Welcome to the DAA-Project wiki!

### Dijkstra’s Algorithm

Dijkstra’s algorithm follows the concept of greedy algorithm which is used to find out the single-source shortest path for a given graph.  

• It can be either directed or undirected.   
• It contains all the weighted edges.   
• It is a connected graph.  

When the user enters a particular zip code shortest distance from that source to all other zip codes have been calculated by Dijkstra’s algorithm. It calculates all the minimum possible distances between the nodes and that distances have been printed using the Print Array method.  

### Quick Sort
  
All the distances which are calculated will be in the unsorted array and that array will be given as input to the Quick Sort which displays all the distances in order (increasing order). 
  
### PrintVehicleDispatch  

Emergency vehicle is searched based on sorted distances (from Quick Sort). To find the value of the node from which we get the shortest available distance comparisons have been made between the sorted and unsorted arrays which is implemented through PrintVehicleDispatched method. After, the availability is found the vehicle will be dispatched from that node and the count for the availability will be decreased by 1. 

### _Application flow_
• When the user performs a request through web application, variables such as zip code entered, and type of the vehicle required have been obtained by the request object present in doPost method which is the main method in our java file using java servlets.  • Depending on the vehicle type selected by the user the type variable will be assigned accordingly  
 
 If vehicletype=fire, type=0    
  If vehicletype=police, type=1  
  If vehicletype=ambulance, type=2  

• Each zipcode used in the algorithm is considered as node for convenience. The distance between different nodes is given as an input to a multidimensional graph.  
• At each node availability of the vehicles have been given through an Array-List called VehicleAvailable.  
• The zipcode value entered by the user is passed as an input parameter to the switch case zipConversion which in turn returns the zip value which is same as the node number.  
• The graph and node value for the zipcode(source) has been then given to the Shortestdiszipcode where Dijkstra’s algorithm is implemented in which it calculates the distance between the source zipcode to all other zipcodes.   
• The output from this algorithm will be the distances between source node to all other nodes and that will be displayed in unsorted order.  
• So, this unsorted array is given as input to the QuickSort algorithm where it takes one element as pivot element and gives the sorted array as the final output.  
• Print Array is the method used to display all the distances obtained from the Quicksort.  
• Both sorted and unsorted arrays are given as input parameters to the printVehicleDispatch method along with the source zipcode and the type of vehicle required.  
• By iterating through the length of sorted list and comparing each element of the sorted list to respective element in the unsorted list the position of required element is found.   
 
 
 
• All the indexes of sorted elements from the unsorted list have been added to an array and by iterating through that index list we are checking the availability of the required element at that particular zipcode.  
• If required vehicle is available at the zipcode which means that vehicleavailable(type)>0 then the vehicle have been dispatched from that destination to the source node and the vehicle availability of that particular type will be decreased by 1 or else if required vehicle is not available at the zipcode then the loop continues to find out a required vehicle from the next nearest zipcode possible. 