## About
Reminizent is designed to be a CRM for marketing individuals, built for OGI Mortgage Bankers in Santa Ana, CA. The major features are a "Contact submission" form to capture leads from the internet, a Dashboard feature that tracks how many people and who they are, and a notes tracking system which logs any types of interaction with a person. It can also compose emails to send to people 'selected'.

Reminizent was created using CSS, Bootstrap, JavaScript, React JS, Redux on the front end with Node.js, Express, bcrypt, JWT and SQL Server on the back end. The email component was built with MailChimp.

## Front End
Components
* Dashboard
* Login
* Customer
* Notes

## Back End
### Controllers
* activity-controller
* admins-controller
* contactactivity-controller
* customer-controller
* subscription-controller

### Routes
* [activity](https://github.com/danieljahn1/reminizent/wiki/Routes---Activity)
* [admins](https://github.com/danieljahn1/reminizent/wiki/Routes:-Admins)
* [contactactivity](https://github.com/danieljahn1/reminizent/wiki/Routes:-ContactActivity)
* [customer](https://github.com/danieljahn1/reminizent/wiki/Routes:-Customer)
* [subscription](https://github.com/danieljahn1/reminizent/wiki/Routes:-Subscriptions)

### SQL Server
* All respective select, insert, update and delete queries are stored within their own stored procedures for each API call.

