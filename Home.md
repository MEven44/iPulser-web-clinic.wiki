Welcome to the iPulser-web-clinic wiki!

# iPulser-web-clinic
---
a clinical website for the iPulser device, aim to enable clinician to test different modalities of the device on
their patients as a base to a full clinical trial


## feature list:
---
### login / signup page
* signup a user (create)
* login a user (read)
* logout a user
* demo user

### trials
* create a trial
* update a trial
* read all trials of a user
* delete a trial

### treatments
* create a treatment
* update a treatment
* read all treatments of a trial
* delete a treatment

### operate a device through bluetooth
* load the treatment to the device
* play the treatment
* pause the treatment
* save treatment to trials

build your trial / update trial / delete trial
build your treatment / update treatment / delete treatment

## User Stories
## Sign up
As an unregistered and unauthorized user, I want to have the option to signup for an account to be iPulser clinician.
through the sign-up page.
* When I arrive to the signup page:
  * I want to enter my name, my education level, email address, and a new password on readable form.
  * I want the site to successfully log me in and take me to the server page.
* If I enter invalid information in the sign up page:
  * I want the site to provide me with notifications about which input fields were invalid.
  

## Log in
As a registered and authorized user, I want to verify authorization and log into iPulser clinician section through the login page.
   * I want to enter my email address and password in a readable form.
   * I want to go to my own home page where I can start working

## Log out
As a registered and authorized user, I want to log out through the log out button found on the server navigation bar.

## design trials
As a registered and authorized user, I want to have the option to design a trial
  * As a user I can create my own trial
  * I can describe my trial scope
  * I can describe the trial in my own words
  * I can update a trial details
  * I can delete a trial

## treatments 
As a registered and authorized user, I want to have the option to design a treatment
  * I can create my own treatment
  * I can update my treatments
  * I can relate my treatment to a specific trial
  * I can update a treatment
  * I can delete a treatment
  * I can try a treatment by assigning it to a device and operate the device from my page
  



connect to iPulser device through bluetooth to treat your trial patients
## [Wire frame](https://docs.google.com/presentation/d/18gtcmdieV-69wFRaNbf8AkQitFpXvz3e14fjdkQoaOo/edit?usp=sharing)
## API Documentation
---

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/session
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "Name": "John",
      "expertise": "Smith",
      "edu": "M.D"
      "email": "john.smith@gmail.com",
      
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/session
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "Name": "John",
      "expertise": "Smith",
      "edu": "M.D"
      "email": "john.smith@gmail.com",
      "token":
      
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/users
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "John",
      "edu": "Smith",
      "specialty": "sport-medicine",
      "email": "john.smith@gmail.com",
      "password": "secret password"
      "confirm-password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "username": "JohnSmith",
      "email": "john.smith@gmail.com",
      "token": ""
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "username": "User with that email already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "name": "name is required",
        
      }
    }
    ```

## patients

### Get all patients of current user

Returns all the patients of current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/patients/:userId
  * Body: none
  
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "patients": [
        {
          "id": 1,
          "name": 1,
          "complaints": "pain",
          "comments": "Yesterday",
          "age": 34
          "gender": "man/women/trans",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "trial_id": "trialsId",
        }
      ]
    }
    ```
### Get details of a patient from an id

Returns the details of a patient specified by its id.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/patients/:trialId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "id": 1,
          "name": "lower back pain",
          "comments": "athlete",
          "complaints": "lower back pain",
          "age": "34",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          
        },
     
     treatments: {
      frequencies:"30"
      comments:"phase 1"
       },
     trials {
      trialId: "trialId"
      trial_scope: "trial_scope"
       }
     }
    ```

* Error response: Couldn't find a trial with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "patient couldn't be found",
      "statusCode": 404
    }
    ```


##trials

### Get all trials created by the Current User

Returns all the trials created by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/trials/@me
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "trials": [
        {
          "id": 1,
          "subject": "lower back pain",
          "trial_manager": userId,
          "trial_scope": "patients ages 20-50 with lower back pain",
          "description": "A song about the past.",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          
        }
      ]
    }
    ```

Returns all the trials 

* Require Authentication: true - admin (or if not admin so without patients details)
* Request
  * Method: GET
  * URL: /api/trials
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "trials": [
        {
          "id": 1,
          "subject": "lower back pain",
          "trial_manager": userId,
          "trial_scope": "patients ages 20-50 with lower back pain",
          "description": "A song about the past.",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          
        }
      ]
    }
    ```

### Get details of a trial from an id

Returns the details of a song specified by its id.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/trials/:trialId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "id": 1,
          "subject": "lower back pain",
          "trial_manager": userId,
          "trial_scope": "patients ages 20-50 with lower back pain",
          "description": "double-blind",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          
        },
     patients: {
        "id": 1,
        "complaint": "Time",
        "age":"34"
        "gender": man
       },
     treatments: {
      frequencies:"30"
      comments:"phase 1"
       },
     }
    ```

* Error response: Couldn't find a trial with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "trial couldn't be found",
      "statusCode": 404
    }
    ```

### Create a trial

Creates and returns a new trial.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/trials
  * Headers:
    * Content-Type: application/json
  * Body without an album:

    ```json
    {
          
          "subject": "lower back pain",
          "trial_manager": userId,
          "trial_scope": "patients ages 20-50 with lower back pain",
          "description": "double-blind",
          
          
        }
    ```

 
* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "id": 1,
          "subject": "lower back pain",
          "trial_manager": userId,
          "trial_scope": "patients ages 20-50 with lower back pain",
          "description": "double-blind",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          
        }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "subject": "trial subject is required",
        "trial scope": "trial scope is required"

      }
    }
    ```

   
### Edit a trial

Updates and returns an existing trial.

* Require Authentication: true
* Require proper authorization: Song must belong to the current user
* Request
  * Method: PUT
  * URL: /api/trials/:trialId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          
          "subject": "lower back pain",
          "trial_scope": "patients ages 20-50 with lower back pain",
          "description": "double-blind",
          
          
        }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "id": 1,
          "subject": "lower back pain",
          "trial_manager": userId,
          "trial_scope": "patients ages 20-50 with lower back pain",
          "description": "double-blind",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          
        }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "subject": "trial subject is required",
        "trial scope": "trial scope is required"
      }
    }
    ```

* Error response: Couldn't find a trial with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "trial couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a  trial

Deletes an existing trial.

* Require Authentication: true
* Require proper authorization: Song must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/trials/:trialId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a trial with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "trial couldn't be found",
      "statusCode": 404
    }
    ```

##treatments

### Get all treatments created by the Current User

Returns all the treatments created by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/treatments/@me
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
       "id": "1",
       "frequencies": ??
       "time":
    user: {
        "id":userId
        "name":"userName"
        "edu":"user education"
        }
     patient: [ 
           { "id":"patientId"
             "complaints":"complaints"
            },
           { "id":"patientId"
             "complaints":"complaints"
            }],
     
      "trials": [
        {
          "id": 1,
          "subject": "lower back pain",
          "trial_manager": userId,
          "trial_scope": "patients ages 20-50 with lower back pain",
          "description": "Double blind",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          
        }
      ]
    }
    ```
### Get all treatments by trial id

Returns all the treatments for a trial id

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/treatments/:trialId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
       "id": "1",
       "frequencies": []
       
    user: {
        "id":userId
        "name":"userName"
        "edu":"user education"
        }
     patient: [ 
           { "id":"patientId"
             "complaints":"complaints"
            },
           { "id":"patientId"
             "complaints":"complaints"
            }],
     
      "trial": [
        {
          "id": 1,
          "subject": "lower back pain",
          "trial_manager": userId,
          "trial_scope": "patients ages 20-50 with lower back pain",
          "description": "Double blind",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          
        }
      ]
    }
    ```

* Error response: Couldn't find a trial with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "trial couldn't be found",
      "statusCode": 404
    }

### Get details of a treatment from an id

Returns the details of a treatment specified by its id.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/treatments/:treatmentsId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "id": 1,
          "frequencies": [
          "Freq-time1": "10,10",
          "Freq-time2": "10,10"
           ]
          
          
        },
     patients: {
        "id": 1,
        "complaint": "Time",
        "age":"34"
        "gender": man
       },
     trial: {
      "id":"1"
      "trial_manager":"userId"

       },
     }
    ```

* Error response: Couldn't find a trial with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "trial couldn't be found",
      "statusCode": 404
    }
    ```

### Create a treatment

Creates and returns a new treatment.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/treatment/:trialId
  * Headers:
    * Content-Type: application/json
 

    ```json
    {
          
          "trialId": "trialId",
     frequencies: {
    ["freq-time1":"20,3", "freq-time2":"15,3", "freq-time3":"1.2,4"]
     }
          "comments": "frequencies for neck pain"
          
        }
    ```

 
* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "id": "treatmentId",
          "trialId":"trialId",
          "frequencies": {
         ["freq-time1":"20,3", "freq-time2":"15,3", "freq-time3":"1.2,4"]
           }
          "trial_manager": userId,
          "trial_scope": "patients ages 20-50 with lower back pain",
          "description": "double-blind",
          "treatment-comments":"comments"
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          
        }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "frequencies": "frequencies are required",
        "comments": "comment is required"

      }
    }
    ```
* Error Response: couldn't find trial id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 404,
      "errors": {
        "message": "couldn't find trial id"
        "status": 404

      }
    }
    ```

   
### Edit a treatment

Updates and returns an existing treatment.

* Require Authentication: true
* Require proper authorization: Song must belong to the current user
* Request
  * Method: PUT
  * URL: /api/treatments/:trialId/:treatmentId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          
          "trialId": "trialId",
     frequencies: {
    ["freq-time1":"20,3", "freq-time2":"15,3", "freq-time3":"1.2,4"]
     }
          "comments": "frequencies for neck pain"
          
        }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "id": "treatmentId",
          "trialId":"trialId",
          "frequencies": {
         ["freq-time1":"20,3", "freq-time2":"15,3", "freq-time3":"1.2,4"]
           }
          "trial_manager": userId,
          "trial_scope": "patients ages 20-50 with lower back pain",
          "description": "double-blind",
          "treatment-comments":"comments"
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          
        }
    ```

* Error Response: couldn't find trial id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 404,
      "errors": {
        "message": "couldn't find trial id"
        "status": 404

      }
    }
    ```



### Delete a  treatment

Deletes an existing trial.

* Require Authentication: true
* Require proper authorization: Song must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/treatments/:trialId/:treatmentId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a treatment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "treatment couldn't be found",
      "statusCode": 404
    }
    ```
# Data Base schema

![Ipulser clinicians data base schema]

![0DA4CD5A-1925-4F80-B293-AD5B52CCFCB1](https://user-images.githubusercontent.com/101289145/203398052-96a70677-4415-40fb-b7d3-6fd86b2c49b4.jpeg)




