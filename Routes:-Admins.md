## Admins
Controls the routes for the admins.

### Routes

#### Anonymous
##### POST Request
``` http://localhost:3000/admin/login/ ```

   Calls the ```login ``` function in the admins-controller. Upon successful login, returns an ojbect which includes a token for use in the API routes.

#### Authenticated (needs a valid JWT token in order to run)
##### GET Requests
* Get All Admins
``` http://localhost:3000/admin/ ```

   Calls the ```index``` function in the admins-controller. Returns all admin records which are not deleted.

* Get Admin By ID
``` http://localhost:3000/admin/id/:id ```

   Calls the ```getById``` function in the admins-controller. Must include the admin ID in the API call. Returns a single admin record based on the ID.

* Get Admin By Email
``` http://localhost:3000/admin/email/:email ```

   Calls the ```getByEmail``` function in the admins-controller. Must include the admin email address in the API call. Returns a single admin record based on the email.

##### POST Request
* Create an admin
``` http://localhost:3000/admin ```

   Calls the ```create``` function in the admins-controller. The password will be hashed and salted by bcrypt.

##### PUT Request
* Update Admin
``` http://localhost:3000/admin/:id ```

   Calls the ```update``` function in the admins-controller. Must include the activity ID in the API call.

##### DELETE Request
* Delete Admin
``` http://localhost:3000/admin/:id ```

   Calls the ```destroy``` function in the admins-controller. Must include the admin ID in the API call.
