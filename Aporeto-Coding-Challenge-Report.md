# Aporeto Coding Challenge 2017 - Report

## WorkFlow

* Developed a library which outputs result of users contributions from a requested date to current date (within 365 days)
* Created a REST service using NodeJS and ExpressJS
* Parsed the output from local API (JSON) into HTML using AngularJS
* Created Unit test cases for server responses using Mocha and SuperTest
* Dockered the entire code

## User Interface

### UI Startup
![](https://github.com/sibicramesh/Aporeto-Coding-Challenge-2017/blob/master/Documentation/UI_Launch.jpg)

### Samples
![](https://github.com/sibicramesh/Aporeto-Coding-Challenge-2017/blob/master/Documentation/UI_Example.jpg)

![](https://github.com/sibicramesh/Aporeto-Coding-Challenge-2017/blob/master/Documentation/UI_Example2.jpg)

![](https://github.com/sibicramesh/Aporeto-Coding-Challenge-2017/blob/master/Documentation/UI_Example3.jpg)

![](https://github.com/sibicramesh/Aporeto-Coding-Challenge-2017/blob/master/Documentation/UI_Example4.jpg)

## Docker

### Docker Build
![](https://github.com/sibicramesh/Aporeto-Coding-Challenge-2017/blob/master/Documentation/Docker_Build.jpg)

### Docker Run
![](https://github.com/sibicramesh/Aporeto-Coding-Challenge-2017/blob/master/Documentation/Docker_Run.jpg)

## Unit Testing

### Unit Test Failed
![](https://github.com/sibicramesh/Aporeto-Coding-Challenge-2017/blob/master/Documentation/Unit_Failed.jpg)

### Unit Test Passed
![](https://github.com/sibicramesh/Aporeto-Coding-Challenge-2017/blob/master/Documentation/Unit_Passed.jpg)

**Note:**

* GitHub allows only 60 requestes per hour for unauthenticated users. Using OAuth you can elevate upto 5000 per hour. Use "/rate_limit" to check your current rate limit

* Events API displays only 30 items but can extend upto a total of 300 using Pagination (https://developer.github.com/v3/#pagination)

* No need to allow CORS manually through browser. Used CORS (https://www.npmjs.com/package/cors) package of NodeJS to allow CORS within the code

## References

https://developer.github.com/v3/

https://angularjs.org/

https://nodejs.org/en/

https://expressjs.com/

https://www.npmjs.com/package/body-parser

https://www.npmjs.com/package/node-datetime

https://www.npmjs.com/package/cors

https://www.npmjs.com/package/mocha

https://www.npmjs.com/package/supertest