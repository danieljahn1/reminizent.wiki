## Activity
Controls the routes for accessing a customer/lead's activity.

### Routes

#### Anonymous
##### POST Request
``` http://localhost:3000/activity/ ```

   Calls the ```create``` function in the activity-controller.

#### Authenticated (needs a valid JWT token in order to run)
##### GET Requests
* Get All Activity
``` http://localhost:3000/activity/ ```

   Calls the ```index``` function in the activity-controller.

* Get Activity By ID
``` http://localhost:3000/activity/id/:id ```

   Calls the ```getById``` function in the activity-controller. Must include the activity ID in the API call.

* Get All Activity By CustomerID
``` http://localhost:3000/activity/customer/:id ```

   Calls the ```getByCustomerId``` function in the activity-controller. Must include the customer ID in the API call.

* Get All Activity By Source
``` http://localhost:3000/activity/source/:source```

   Calls the ```getByCustomerSource``` function in the activity-controller. Must include the source type in the API call.

##### PUT Request
* Update Activity
``` http://localhost:3000/activity/:id ```

   Calls the ```update``` function in the activity-controller. Must include the activity ID in the API call.

##### DELETE Request
* Delete Activity
``` http://localhost:3000/activity/:id ```

   Calls the ```destroy``` function in the activity-controller. Must include the activity ID in the API call.
