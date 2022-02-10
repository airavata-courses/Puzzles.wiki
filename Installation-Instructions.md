This page contains the installation instructions for our project

## Prerequisites for the application
- NodeJS
- Jenkins (For CI)
- Java 11
- MySql version 8
- MongoDB
- Angular
- Bootstrap
<hr>

## Authentication Micro service Installation


### To run the service/server

``` 
cd ./p1-auth-service
```
```
npm install
```
```
npm start
```
<hr>

## Gateway Micro service installation instruction

# To run the following service/server
``` 
cd ./p1-gateway-service
```
```
npm install
```
```
npm start
```
<hr>

## User History Micro service Installation Instruction

- Run the sql file : create.sql using the command line 
```
source <path to create.sql file>
```
- Once the database and table have been created, run the below command
```
java -jar <path to SpringBootSearchServiceProject-0.0.1-SNAPSHOT.jar>
```
<hr>

## Profile Micro Service Installation Instruction

## To run the following service/server

``` 
cd ./p1-profile-service
```
```
npm install
```
```
npm start
```

<hr>

## Radar Micro Service using Flask Installation Instructions

 Installation steps - 
**Install virtual enviroment package**
```
python -m pip install --user virtualenv
```

**Create environment**
```
Windows: py -m venv env
```
```
Ubuntu: python3 -m venv env
```

**Activate environment**
```
Windows: .\env\Scripts\activate
```
```
Ubuntu: source env/bin/activate
```

**Check if inside the venv**
```
where python
```

**Install packages**
- Instal Numpy first (Required to install Py-ART)
```
pip install numpy
```
```
pip install -r requirements.txt
```

### Run
```
py server.py
```

<hr>

## User Interface Installation Instructions


  **Navigate to the Project Directory**
  ```
  cd /p1-ui
  ```
  **Install the dependencies**

  ```
  npm install
  ```
  **Start the server**
  ```
  npm start
  ```
