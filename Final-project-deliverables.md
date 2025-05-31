# Slides progress:

## Analytics:
### 1. Business questions:
![image](https://github.com/user-attachments/assets/e28708e1-b234-42e2-889c-d9e9c8457501)
Examples of good business questions:
* What are the user's buying patterns? (Type 2/4)
* What are the preferred sections of the marketplace? (Type 2/3/4)
* Which is the code/feature where the app frequently crashes? (Type 1)
* Which core functionalities are not being used in the marketplace? (Type 3)
* How many users download the application per month? (Type 1)
* Which sections do the users spend most of the time in the app? (Type 2/3)
* What users require more time in the laboratory? (Type 2/3)
* How long does a user take to fill out a reservation? (Type 2/3)
* What is the app's average usage time? (Type 1/2)
* What are the most visited equipment manuals in the app? (Type 2/4)
* Where do students prefer to consult the equipment: QR code or by searching in the list? (Type 3)
* What is the most used equipment according to reservations? (Type 2/4)

### 2. Visualization Data Map:
![image](https://github.com/user-attachments/assets/f5872cf5-ac80-4015-b206-ae89f3dd3d14)

### 3. Data pipeline:
* Source -> Transformations -> Target
* Pipeline layers:
1. Ingestion: reading form data source
2. Integration: give adequate data format for the pipeline
3. Storage: Saves data to the system
4. Processing: aggregation, mix, calculate
5. Presentation: present insights through dashboards, emails, SMS, push notifications
![image](https://github.com/user-attachments/assets/5e82ce4b-3369-41e5-94ae-abf87ede301b)



## UI Design:
* Skeumorphism design in jetpack compose.
* Differentiate sections with symbols/colors:
![image](https://github.com/user-attachments/assets/e6ba7f1d-004a-43f6-9a7d-fb18f11a9fcd)
* Neumorphism:
![image](https://github.com/user-attachments/assets/3c6d7ec7-03ab-4aea-8400-2d281430364f)

* We can make the app look like wood, like a drawer or closet:
![image](https://github.com/user-attachments/assets/8dc3f9cf-5945-4c24-8ad5-c5024560abae)
![image](https://github.com/user-attachments/assets/a3097441-3e76-46db-bd51-75192e6d018b)
![image](https://github.com/user-attachments/assets/1adbf619-fac8-47d3-807c-8de278e4a668)

* Colors:
![image](https://github.com/user-attachments/assets/6cdddc9b-172c-46dc-bf2a-ab550b2f4356)
![image](https://github.com/user-attachments/assets/0c6ec163-979d-4878-a894-c428ff5c064d)

* Fonts:
![image](https://github.com/user-attachments/assets/c132a535-1b81-4033-b1d7-6f7ea5b00807)


* Navigation style:
![image](https://github.com/user-attachments/assets/5e198f49-646c-4462-9fb0-5a1cab12212d)
![image](https://github.com/user-attachments/assets/94b1a4ba-519c-4a23-8f95-b5f12f904a38)

## Android strategies:
* Use onSaveInstanceState() to save and restore UI state data if the activity goes to the background and is terminated

![image](https://github.com/user-attachments/assets/01274ece-2b93-4105-9f0a-9e8425c5b694)
![image](https://github.com/user-attachments/assets/f695c765-caf3-418f-9860-f47b03845c0f)
![image](https://github.com/user-attachments/assets/fd476f84-43d5-4f46-aaf9-9061a2029db3)

* Use intents to share data between activities (like opening a location on GoogleMaps)

# App design:
* home view -> product view -> chat -> buy
* catalogue view -> product view -> chat -> buy
* shopping cart -> product view, chat
* message -> chat
* post -> product view
* profile -> product view, logout

# Sprint 2:
### 1. Business questions:
List the BQ with their type and rationale.
### 2. Analytics pipeline:
Describe and deliver a diagram of the analytics pipeline, and implement it.
### 3. Provide complete architectural design:
Architecture, design patterns and tactics.
### 4. List of implemented features:
* 1 functionality that uses at least one sensor.
* 1 functionality that answers type 2 questions.
* 1 functionality that is context aware.
* 1 functionality that is considered smart features.
* 1 functionality that allows user authentication.
* 1 functionality that uses external services.

User authentication -> Google Firebase
Backend database and storage -> Supabase
Chat SDK -> Zegocloud
Analytics of events -> Google analytics
Maps -> Google Maps API

# Sprint 3: 
### 1. Eventual connectivity strategies:
Design solutions with eventual connectivity strategies, describe the scenarios you are going to manage and how the app will behave on them.
### 2. Implement 2 new business questions:
### 3. Implement 1 multi-threading/concurrency strategy:
### 4. Implement 1 local storage strategy:
### 5. Implement eventual connectivity strategies in every functionality:
### 6. Implement 1 caching strategy:

# Sprint 4:
### 1. Value proposition:
### 2. Design, implement and justify micro-optimization strategies:
Evaluate performance using the profiling tool, implement the strategy and test it again.
### 3. Implement new features:
* Multithreading/concurrency strategy:
* Local storage strategy:
* Caching strategy:
* Eventual connectivity strategy:
### 4. Implement 2 new views:
### 5. Implement 2 new business questions:

