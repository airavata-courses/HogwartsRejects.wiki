### ## Release for Assignment 1

https://github.com/airavata-courses/HogwartsRejects/releases/tag/0.0.2


### ##Jetstream instance

http://js-171-174.jetstream-cloud.org:30000/


### ## Jenkins instance

http://149.165.170.21:8080/



**

# **J Meter Testing**

**
**


***# (1) Testing Login API***
Testing the login api with a fixed pair of user and password. Testing with different requests per 10 second window:
50 hits per second (500 hits in 10second window):
![enter image description here](https://github.com/airavata-courses/HogwartsRejects/blob/jmeter-tests/login%20Api/login500.png?raw=true)
**
100 hits per second (1000 hits in 10second window):
The test starts failing here since in results we see error responces
![enter image description here](https://github.com/airavata-courses/HogwartsRejects/blob/jmeter-tests/login%20Api/login1000.png?raw=true)
***# (2) Testing Register API***
Testing the login api with a fixed pair of user and password. Testing with different requests per 10 second window:
50 hits per second (500 hits in 10second window):
![register500.png](https://github.com/airavata-courses/HogwartsRejects/blob/jmeter-tests/register%20api/register500.png?raw=true)
100 hits per second (1000 hits in 10second window):
![register1000.png](https://github.com/airavata-courses/HogwartsRejects/blob/jmeter-tests/register%20api/register1000.png?raw=true)
**
500 hits per second (5000 hits in 10second window):
Here as visible the server stops responding at all we assume is the breaking point
![register5000.png](https://github.com/airavata-courses/HogwartsRejects/blob/jmeter-tests/register%20api/register5000.png?raw=true)

***# (1) Testing Fetch user Jobs API***
Testing the login api with a fixed pair of user and password. Testing with different requests per 10 second window:
50 hits per second (500 hits in 10second window):
![jobs500.png](https://github.com/airavata-courses/HogwartsRejects/blob/jmeter-tests/jobs%20api/jobs500.png?raw=true)
**
100 hits per second (1000 hits in 10second window):
The server stops responding at this point so we conclude its the breaking point
![jobs1000.png](https://github.com/airavata-courses/HogwartsRejects/blob/jmeter-tests/jobs%20api/jobs1000.png?raw=true)