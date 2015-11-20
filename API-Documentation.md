1. **Login**

URL: /Login
Explanation: to check user’s credentials
Example Request Body: 
{
“userEmail”:”erdem@gmail.com”,
“userPassword”:”123456”
}
Example Response Body:
{“errorJSON”:null }
Error Response Body:
{“errorJSON”:”error” }

2. **	Signup**

URL: /Signup
Explanation: to sign up the user with given credentials
Example Request Body: 
{
“userName”:”erdem”,
“userSurname”:”Tor”,
“userEmail”:”erdem@gmail.com”,
“userPassword”:”123456”,
“userRole”:”undergraduate”
}
Example Response Body:
{“errorJSON”:null}
Error Response Body:
{“errorJSON”:”error” }
