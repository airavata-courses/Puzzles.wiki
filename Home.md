## Weather Application [(Complete Code)](https://github.com/airavata-courses/Puzzles/tree/p1-developer)

## **Napkin Diagram**

<p align="center">
  <img src="https://user-images.githubusercontent.com/41895348/152666077-32fc80d8-b0cb-46be-8cdb-80ffa1af4d30.jpg" alt="napkin" width="600" height="600">
</p>

## **Architecture Diagram**

<p align="center">
  <img src="https://user-images.githubusercontent.com/57348155/152895174-fe3a5b99-056f-46c9-83af-25e361d31747.jpg" alt="architecture" width="800" height="400">
</p>

## **Technologies Used**

#### 1. **Frontend** - Angular
#### 2. **API gateway** - Express Node JS
#### 3. **Authentication Service** - Google Authentication OAuth2, JWT (JSON Web Token) .
#### 4. **Data retrieval and Plotting** - Fast API Python, AWS S3.
#### 5. **User History Service** - Spring Boot Java, MySQL
#### 6. **Profile service** - Node JS, Mongo DB
#### 7. **Communication Protocol** - REST API

## **Services**

### **1. [API Gateway](https://github.com/airavata-courses/Puzzles/tree/p1-gateway)**

- The gateway acts as the single point of contact for the frontend service and connects multiple microservices at the backend through REST APIS. 

- Connecting microservices -

  1. Authentication Service
  2. Profile Service
  3. Radar Service
  4. User History

### Prerequisites
- NodeJS
- Jenkins (For CI)

---

### **2. [Authentication Service](https://github.com/airavata-courses/Puzzles/tree/p1-auth)**

- The authentication service handles user registration, login and Google OAuth2 Sign-in. It handles the user session by using JWT which is passed from backend to frontend in the form of httpOnly cookie.

- Connecting microservices -
  1. Gateway Service
  2. Profile Service

### Prerequisites
- NodeJS
- Jenkins (For CI)

---

### **3. [Profile Service](https://github.com/airavata-courses/Puzzles/tree/p1-profile)**

- The profile service is responsible for creating and updating user profiles received from Auth Service. It uses MongoDB for user profile storing and retrieving.

- Connecting microservices -
  1. Gateway Service
  2. Authentication Service

### Prerequisites
- NodeJS
- MongoDB
- Jenkins (For CI)

---

### **4. [Radar Service](https://github.com/airavata-courses/Puzzles/tree/p1-radar)**

- The service fetches data from Nexrad data source (AWS S3) and generates a reflectivity graph which is then stored in the database using User History service

### Prerequisites
- Python 3.3 and newer
- PIP

---

### **5. [User History](https://github.com/airavata-courses/Puzzles/tree/p1-history)**

- This service stores the data which is currently searched by the user
### Prerequisites
- Java : openjdk 11.0.13 2021-10-19
- MySql : mysql  Ver 8.0.28
