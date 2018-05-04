## ContactActivity
Controls the routes for accessing a customer/lead's ContactActivity within the CRM portal.

### Routes

#### Authenticated (needs a valid JWT token in order to run)
##### GET Requests
* Get All ContactActivity
``` http://localhost:3000/contactactivity/ ```

   Calls the ```index``` function in the contactactivity-controller.

* Get ContactActivity By ID
``` http://localhost:3000/contactactivity/id/:id ```

   Calls the ```getById``` function in the contactactivity-controller. Must include the ContactActivity ID in the API call.

* Get All ContactActivity By AdminID
``` http://localhost:3000/contactactivity/admin/:id ```

   Calls the ```getByAdminId``` function in the contactactivity-controller. Must include the admin ID in the API call.

* Get All ContactActivity By Contact Method
``` http://localhost:3000/contactactivity/source/:contactmethod```

   Calls the ```getByContactMethod``` function in the contactactivity-controller. Must include the contact method in the API call.

##### POST Request
* ``` http://localhost:3000/contactactivity/ ```

   Calls the ```create``` function in the contactactivity-controller.

##### PUT Request
* Update ContactActivity
``` http://localhost:3000/contactactivity/:id ```

   Calls the ```update``` function in the contactactivity-controller. Must include the ContactActivity ID in the API call.

##### DELETE Request
* Delete ContactActivity
``` http://localhost:3000/contactactivity/:id ```

   Calls the ```destroy``` function in the contactactivity-controller. Must include the ContactActivity ID in the API call.
