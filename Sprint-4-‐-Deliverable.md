# 1. Fixes from Sprint 2 and Sprint 3:
If you haven’t done it yet, implement all the features from Sprint 2 and 3. If you
have to change or improve any feature because of the feedback that you received
in the oral exam, you should do it

* Funcionalidades del Sprint 2 y 3
1. ✅ Login/Register view con firebase authentication
2. ✅ Home view con productos recomendados (bottom navigation bar, featured products, falta weather integration)
3. ✅ Discover view con catalogo de todos los productos (search bar, filters)
4. ✅ Post view para crear un nuevo post (device camera)
5. ✅ Map view para revisar tiendas cercanas (Google Maps API)

* Funcionalidades del Sprint 4 (abajo se especifican los detalles de estas funcionalidades)
6. ✅ Product view para revisar posts creados localmente:

<p align="left">
  <img src="https://github.com/user-attachments/assets/44208ea8-414b-4ec5-8061-0b22a79b3013" width="200"/>
  <img src="https://github.com/user-attachments/assets/797c0fdb-0357-4723-854b-6a03533f696e" width="200"/>
</p>

7. ✅ Favorites view para revisar productos favoritos:

<p align="left">
  <img src="https://github.com/user-attachments/assets/5e6cd1fd-fdfe-4987-9d78-161f2910f68e" width="200"/>
  <img src="https://github.com/user-attachments/assets/28ba84b1-6e5d-463c-9b63-ef440d39a3c6" width="200"/>
</p>

* Estrategias implementadas:
1. Local storage:
2. Caching:
En el archivo FavoritesRepository.kt, se implemento la siguiente estrategia de caching. Almacena en memoria RAM el conjunto de IDs de productos favoritos en la variable privada "cachedFavoriteIds". La primera vez que se necesita esta informacion, se carga desde SharedPreferences. Las siguientes veces se usa desde la memoria RAM, lo cual mejora el rendimiento. De igual manera, al agregar o eliminar un favorito, se actualiza tanto en cache de memoria como en el backend, asegurando consistencia. Esta tecnica permite mantener la persistencia entre sesiones, asegurando la resiliencia ante fallos. 

<img src="https://github.com/user-attachments/assets/0d8ce26d-cdaa-4684-9bed-53fc493c616d" width="250"/>

3. Multithreading/concurrency:
En el archivo FavoritesViewModel.kt se implemento la estrategia de multithreading, utilizando corrutinas de Kotlin con el viewModelScope para ejecutar tareas en segundo plano sin bloquear la interfaz del usuario. Las funciones mostradas se ejecutan en el hilo Dispatchers.IO y los resultados se envian al hilo principal Dispatchers.Main para actualizar el estado observable LiveData. De este modo, se asegura una interfaz fluida mientras las operaciones se realizan en segundo plano.

<img src="https://github.com/user-attachments/assets/1e1c4aef-7270-4db0-8bc5-1e3ef461e6d0" width="250"/>


4. Eventual connectivity:

# 2. Value Proposition:
Propose and justify the value proposition of your app basing on
your implemented features, implemented business questions, proposed revenue
model, and collected data. (This is evaluated in the Wiki)

# 3. Micro-optimization strategies:
## Part 1.
### Performance Analysis: Profiling Telemetry with Android Studio
As part of the continuous improvement process in our app development, we conducted a detailed performance analysis focused on the post creation feature and the navigation through the "Created Posts" screen. The main objective was to identify bottlenecks in CPU usage, memory consumption, and thread handling, and then apply micro-optimizations to ensure more efficient use of the device’s resources.
#### Initial State Before Micro optimizations
Before applying any changes, we ran a Telemetry session using Android Studio while navigating through the created posts screen. Below is the screenshot showing the initial state:
![image](https://github.com/user-attachments/assets/44e07460-542d-4f2e-b3fc-b1c227d667ee)

From a preliminary perspective, we observed several relevant aspects:

* Memory usage was close to 250 MB, with a large portion categorized as Others, which suggests accumulation of temporary objects or buffers not being released properly.

* CPU showed frequent spikes above 50%, likely caused by unnecessary recompositions in the post list.

* The number of active threads was around 89. While no leaks were detected, there was inconsistent and unpredictable activity in the RenderThread.

#### Applied Micro-Optimizations
Based on the previous observations, we implemented the following targeted adjustments in the code:

- Use of remember for the ViewModel and derivated states, to avoid redundant recompositions.

![image](https://github.com/user-attachments/assets/245b30a0-1803-41bc-a7c0-10f68222b634)

- Removal of unnecessary states that were being recalculated without need.
![image](https://github.com/user-attachments/assets/d780aca5-38d5-4609-9595-ca48a77574ff)

- Proper use of LazyColumn and items() with a unique key for each item, ensuring more efficient rendering of the list.
![image](https://github.com/user-attachments/assets/379e9dd9-73b0-4ab9-b19f-5f2d643f265a)

- Minimization of unnecessary effects such as LaunchedEffect without dependencies, which could cause unneeded repeated executions.

#### Results After Optimization
After applying the improvements, we repeated the navigation and post creation process, resulting in the following performance profile:

![image](https://github.com/user-attachments/assets/ae0ef634-e2d1-4c36-9732-8c37bd74acde)


The results were positive:

* Memory usage stabilized at 232.7 MB, without progressive growth and with reduced fragmentation. The Others category remained, but without unexpected increases.

* CPU activity significantly decreased, with most spikes staying below 50%, indicating a reduction in unnecessary recompositions.

* The number of active threads remained stable (between 80 and 89), with no signs of excessive creation or blocking, and with lower activity in the RenderThread.

#### Conclusion

The applied changes had a noticeable impact on the app’s performance, although not in an abrupt or dramatic way. This is expected, given that the application is relatively small and does not yet contain many potential "leak" points or heavy processing areas. While there were measurable improvements in CPU usage and memory stabilization, the optimizations did not result in drastic changes. Nevertheless, this reinforces the value of continuous profiling and adherence to best practices—such as efficient state handling and minimizing unnecessary recompositions in Jetpack Compose—even in early-stage or lightweight applications.

# 4. Implement 2 new business questions.
Para facilidad propongo hacer estas BQ con Firebase Analytics? 