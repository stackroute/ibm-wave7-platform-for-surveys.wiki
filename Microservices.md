## **Introduction To Microservices:**
Microservice architecture is a method of developing software systems. Its focus is building small, reusable, scalable services. Applying Microservices becomes very important when you have to create services for polyglot devices: wearables, Internet of Things (IOT), mobile, desktop, and web. The trend towards providing services for rich, native mobile application and web applications started the trend towards Microservices adoption. This is one reason why microservices lean heavily on web technologies like HTTP/REST/WebSocket with JSON, Message Pack, and their ilk. The web technologies provide a low barrier to entry and least common denominator to communication.

The closest to a standard definition of microservices is Microservices by James Lewis and Martin Fowler.

## **Key ingredients to microservices architecture are:**
Independently deployable, small, domain-driven services
communication through a well-defined wire protocol usually JSON over HTTP (curl-able interfaces)
Well defined interfaces and minimal functionality
Avoiding cascading failures and synchronous calls - reactive designing for failure

## **Microservices in Platform for Surveys:**
1. user-registration-service
2. login-authentication-service
3. survey-service
4. mail-service
5. user-response-service

### **user-registration-service:**
user-service performs the registration functionality. It gets the username, email, password and role of the user(Surveyer, Respondent). This data is published through kafka and uses mongodb to store the data. End point is "signup".

**_API methods in user-registreation-service :_**


**userRegistration.saveUser**

 Endpoint : "/user"

 Params : user object 

 HttpMethod : Post


**userRegistration.getAllUsers**

 Endpoint : "/user"

 HttpMethod : Get


**userRegistration.deleteUser**

 Endpoint : "/user/{id}"

 Params : userId  

 HttpMethod : Delete


**userRegistration.updateUser**

 Endpoint : "/user/{id}"

 Params : user object, userId  

 HttpMethod : Put


**userRegistration.getUserById**

 Endpoint : "/user/{id}"

 Params : userId  

 HttpMethod : Get


**userRegistration.getUserByEmail**

 Endpoint : "/userByEmail/{email}"

 Params : email  

 HttpMethod : Get


**userRegistration.saveUserEmail**

 Endpoint : "/saveEmail"

 Params : user object  

 HttpMethod : Post 


**userRegistration.getAllMails**

 Endpoint : "/allMails"

 HttpMethod : Get



### **login-authentication-service:**
login-service allows only the authenticated users to login. It consumes the data from User-registration service through kafka and uses Mysql to store the data in database. It also publishes the data through kafka. 

**_API methods in login-authentication-service :_**

**login.createAuthenticationToken**

 Endpoint : "/authenticate"

 Params : JWTrequest 

 HttpMethod : Post


**login.saveUser**

 Endpoint : "/register"

 HttpMethod : Post


**login.authenticate**

 Endpoint : "/authenticate"

 Params : username, password 

 HttpMethod : Get


**survey-service:**
survey-service allows the user to create, update, delete surveys. It consumes the data from user-registraion-service through kafka when the user is registered. It also allows the user to save, update, delete the survey questions. 

**_API methods in survey-service :_**

**survey.saveSurvey**

 Endpoint : "api/v1/survey"

 Params : survey object, surveyorId

 HttpMethod : Post


**Survey.getAllSurveys**

 Endpoint : "api/v1/survey"

 HttpMethod : Get


**survey.deleteSurvey**

 Endpoint : "api/v1/survey/{id}"

 Params : surveyId

 HttpMethod : Delete


**survey.updateSurvey**

 Endpoint : "api/v1/survey"

 Params : survey object

 HttpMethod : Put


**survey.getSurveyById**

 Endpoint : "api/v1/survey/{id}"

 Params : surveyId

 HttpMethod : Put


**survey.post**

 Endpoint : "api/v1/publish"

 HttpMethod : Post


**survey.getRecomentadions**

 Endpoint : "api/v1/recommendations/{id}"

 Params : surveyId

 HttpMethod : Get
  

**survey.surveyExpiryCheck**

 Endpoint : "api/v1/expiryCheck"

 Params : surveyId

 HttpMethod : Get


**survey.getRelatedSurveys**

 Endpoint : "api/v1/relatedSurveys"

 Params : surveyId

 HttpMethod : Get


**question.saveQuestion**

 Endpoint : "api/v1/question"

 Params : question object

 HttpMethod : Post


**question.saveQuestionToSurvey**

 Endpoint : "api/v1/questionToSurvey"

 Params : question object, surveyId

 HttpMethod : Post


**question.getAllQuestions**

 Endpoint : "api/v1/question"

 HttpMethod : Get


**question.deleteQuestionFromSurvey**

 Endpoint : "api/v1/question/{id}"

 Params : surveyId

 HttpMethod : Delete


**question.updateQuestion**

 Endpoint : "api/v1/question"

 Params : question object, surveyId, questionId

 HttpMethod : Update


**surveyor.saveSurveyor**

 Endpoint : "api/v1/saveSurveyor"

 Params : surveyor object

 HttpMethod : Post


**surveyor.deleteSurveyor**

 Endpoint : "api/v1/surveyor/{id}"

 Params : surveyorId

 HttpMethod : Delete


**surveyor.updateSurveyor**

 Endpoint : "api/v1/surveyor"

 Params : surveyor object

 HttpMethod : Update


**surveyor.getSurveyorById**

 Endpoint : "api/v1/surveyor/{id}"

 Params : surveyorId

 HttpMethod : Get


### **mail-service:**
mail-service allows the user to send mails to respondents. 

**_API methods in mail-service :_**

**mail.send**

 Endpoint : "send-mail"

 Params : mail object

 HttpMethod : Post


### **user-response-service:**
user-response-service allows the user to submit the responses. 

**_API methods in user-response-service :_**

**response.saveResponse**

 Endpoint : "api/v1/response"

 Params : response object

 HttpMethod : Post


**response.saveResponseList**

 Endpoint : "api/v1/responseList"

 Params : response list

 HttpMethod : Post
  

**response.getAllUsers**

 Endpoint : "api/v1/response"

 HttpMethod : Get


