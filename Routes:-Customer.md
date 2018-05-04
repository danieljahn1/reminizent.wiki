## Customer
Controls the routes for accessing a customer.

### Routes

#### Anonymous
##### POST Request
``` http://localhost:3000/customer/ ```

   Calls the ```create``` function in the customer-controller. Creates a new customer record.

#### Authenticated (needs a valid JWT token in order to run)
##### GET Requests
* Get All Active Customers
``` http://localhost:3000/customer/active ```

   Calls the ```getActiveCustomers``` function in the customer-controller. Returns all customers who are not deleted.

* Get Customer By ID
``` http://localhost:3000/customer/id/:id ```

   Calls the ```getById``` function in the customer-controller. Must include the Customer ID in the API call. Returns a single customer.

* Get Customer By Email
``` http://localhost:3000/customer/email/:email```

   Calls the ```getByEmail``` function in the customer-controller. Must include the customer's email in the API call. Returns a single customer.

* Get All Customers By Company
``` http://localhost:3000/customer/company/:company```

   Calls the ```getByCompany``` function in the customer-controller. Must include the company name in the API call. Returns customers associated with a specific company.

##### PUT Request
* Update Customer
``` http://localhost:3000/customer/:id ```

   Calls the ```update``` function in the customer-controller. Must include the Customer ID in the API call.

##### DELETE Request
* Delete Customer
``` http://localhost:3000/customer/:id ```

   Calls the ```destroy``` function in the customer-controller. Must include the Customer ID in the API call.
