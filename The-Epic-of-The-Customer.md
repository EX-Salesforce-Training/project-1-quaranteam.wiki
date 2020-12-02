## _The Epic of the Customer:_

### A customer must create an account in order to access information about their packages.
* Set up a community, role hierarchy and Visualforce page
* Connect objects to the roles
* Set the roles, profiles, and permissions
* Ensure security does not give customers access to records that are not related to them

### A customer must be able to locate and or change their address and name (information) in the system so that their contact information is accurate.
* Make sure when a record is updated, all related records and fields are updated automatically
* Be able to search a record by address and name

### A customer must be able to see all their packages, past, present, and future, so that they can know the delivery status (and be able to notify support if any packages are missing).
* Add mail object to the community 
* Make sure each customer has a personal account (combination of Account and Contact)
* _Create a web to case process for any problems with delivery_

### A customer must see list of past deliveries to check if a package is missing or if there were any errors in delivery.
* Create an empty array / list that will automatically add an element to that users page once a mail record with their address or name is created 
* Could this also be done with tracking field history? Similar to adding stops to a route?

### A user must be able to enter a tracking code and find shipping details in order to find information about a specific package.
* Figure out how to generate a unique code when a mail record is created (symbol JS?)
* Map Symbol to mail record (automatically done?)