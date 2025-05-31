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

## Local storage:
![image](https://github.com/user-attachments/assets/d8bfa060-8700-4fa0-aa5e-026ef48d728e)

* How much storage does the app require? The app requires very little storage, as most information is gonna be stored remotely in the backend.
* Should the data be private? There is no sensitive data (no credit card information, no personal sensitive info). User info is gonna be stored remotely.
* How reliable should data access need to be? There is no data required on startup, as most is gonna be fetched remotely, thus private local storage is not needed.
* What kind of data do you need to store? Remote storage -> Database, product pictures, user information. Shareable media will be public, taken pictures of products when making a post. Receipts for purchases will be stored in public storage.
* Persistent or transient data? Transient, data doesn't need to be available across sessions.

* ✅ Private Preferences: It is good for data that: persists across app sessions, belong only to current device, are small and simple. Key-value structure, persisted across sessions, SharedPreferences, private data that can only be accessed by the app. Good for local preferences or settings for the app!!! (language, dark/light mode, notification settings), autologin (keep signed in)
![image](https://github.com/user-attachments/assets/8ba3e02e-beb8-4d65-91be-3e8420fcc43d)
![image](https://github.com/user-attachments/assets/168af0b4-d1d1-457f-b8f8-0ecdb3786450)
![image](https://github.com/user-attachments/assets/ee7498c8-4ad4-4aa8-8120-563f7b60e25b)


* ✅ Private Database: Room database storage, to persist post JSON or queryable data. Post(name, description, image reference)

* ✅ Private App-Specific files: Private unstructured data, can only be accessed by the app. The files are removed when the app is uninstalled. Dedicated location for persisted files and cached data. This is good for storing app specific files alone, like photos.

![image](https://github.com/user-attachments/assets/268dd930-d6b3-44e0-a006-d98f30991830)

* ✅ Public shared external storage. Not needed for write operations because it's for data that is shareable among apps, or that need to be persisted after the app is uninstalled. It's saved directly to the device's directory. This is like when Instagram saves a posted photo on the device's gallery. The problem is that it can be deleted. BUT I will use it for READ operations, for retrieving images from the device's gallery when making a post.

![image](https://github.com/user-attachments/assets/d9ad52be-7c44-4e09-b9ef-5a2cd627ff9f)

## Eventual connectivity: Enable offline functionalities to improve user experience: consistency between local and remote storage, persistence when device runs out of battery, persistence of data when the user is filling a lot of information.

Coordinate local storage + data retrieving and fetching strategies.
### Retrieving strategies:
* Always offline.
* Offline first. Cache falling back to network: Always retrieve data from cache/localstorage, if there is a miss, then ask for backend services. Cache then network: Cached data is shown first, then updated when network arrives.
* ✅ Online first. Network falling back to cache: The app is provided with backend information, but if network fails, you provide an older cached version. Cached on network response: The data is fetched from network and replicated locally on cache. 
* ✅ Always online. Network only: Data is always requested from the network because it is expensive to keep local storage. This is the strategy used, because it's a marketplace with the possibility of thousands of posts, so it must be stored in the backend services, and this data is always fetched online.
* ✅ Generic fallback. If you want to retrieve something either from cache or network, then provide a generic fallback. 

### Fetching strategies:
* ✅ Pull on user demand: always fetch backend data when user opens a view/functionality. This works for fetching products.
* ✅ Expiration policy: this works for continually fetching chat notifications and price changes every X seconds.

### Antipatterns / connectivity scenarios:
Check antipatterns when debugging the app. What happens if the user logs in or posts a product when there is no connectivity??? What happens if an user hits a button multiple times?

### Eventual connectivity strategies:
* ✅ Shopping cart. Network, falling back to cache.
![image](https://github.com/user-attachments/assets/47042cfc-b4f4-4f1f-beb4-8c71dacf3e7e)
* ✅ Connection checks and banners on every screen. Don't leave a white page or blank space if there is no connection. Mostrar "gatico sin conexion". Red banner when connection is lost. Green banner when connection is restored.
* ✅ Cache for last 10 products when there's no internet. 
* ✅ onSaveInstanceState() used for saving transient information like the text in an EditText widget.
* ✅ Low battery scenarios:
![image](https://github.com/user-attachments/assets/8fda0750-f789-4739-8b6f-04692db548ae)
![image](https://github.com/user-attachments/assets/212cf562-78cd-4b74-a4e8-a9e806235863)

### Caching strategies:
* LRU for fetching products!!! Instead of loading ALL products, just fetch some of them and show the last recently used, remove the rest.
![image](https://github.com/user-attachments/assets/b588c647-d079-4e45-b2cd-89f4c4485a7a)
* Use glide for showing images accorrding to URL 
![image](https://github.com/user-attachments/assets/f4da2d7e-aa50-4bea-b79c-1405c80ac652)

## Multithreading strategies:
* ANR: if the response time is larger than 5 seconds.
* Causes: IO access to remote source, complex computation, overdrawing, excessive GC.
* Strategy: avoid blocking the main thread.
* Solutions: caching, remote delegation, GUI optimization, memory management, multithreading, suspend functions, futures, isolates, streams.
* KOTLIN works with coroutines and suspend functions.


# App design:
* home view -> product view -&*> chat -> buy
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

