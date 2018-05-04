## Subscriptions
Controls the routes for accessing the subscriptions.

### Routes

#### Anonymous

##### GET Requests
* Get Hashed Email
``` http://localhost:3000/subscriptions/:hashedemail ```

   Calls the ```getByEmail``` function in the subscription-controller.

##### POST Request
``` http://localhost:3000/subscriptions/ ```

   Calls the ```create``` function in the subscription-controller.

##### PUT Request
* Update Customer
``` http://localhost:3000/subscriptions/:hashedemail ```

   Calls the ```update``` function in the subscription-controller. Must include the hashed email in the API call.

##### DELETE Request
* Delete Customer
``` http://localhost:3000/subscriptions/unsubscribe/:hashedemail ```

   Calls the ```unsubscribe``` function in the subscription-controller. Must include the hashed email in the API call.
