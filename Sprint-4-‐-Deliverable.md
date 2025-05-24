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
A local database was created using Room. It includes its own Repository, DAO, and Entity to manage the data stored on the device.
Repository:
![image](https://github.com/user-attachments/assets/0c3989fd-bcb6-4d3f-a2b7-c967b8774f31)
DAO:
![image](https://github.com/user-attachments/assets/42fe0a36-1919-48a5-9e10-c8972c594ef3)
Entity:
![image](https://github.com/user-attachments/assets/ff66d9e3-6a80-48c9-98f8-41137d2e1a60)

For the post creation functionality, it was decided that upon clicking the Submit Post button, a new entry would be inserted into the local database. This approach allows us to test and validate the application's core functionality without relying on a remote server.
Additionally, a new screen called PostsCreated was developed to display the list of posts stored locally. This screen retrieves data directly from the local Room database and reflects any new posts created by the user.

2. Caching:
En el archivo FavoritesRepository.kt, se implemento la siguiente estrategia de caching. Almacena en memoria RAM el conjunto de IDs de productos favoritos en la variable privada "cachedFavoriteIds". La primera vez que se necesita esta informacion, se carga desde SharedPreferences. Las siguientes veces se usa desde la memoria RAM, lo cual mejora el rendimiento. De igual manera, al agregar o eliminar un favorito, se actualiza tanto en cache de memoria como en el backend, asegurando consistencia. Esta tecnica permite mantener la persistencia entre sesiones, asegurando la resiliencia ante fallos. 

<img src="https://github.com/user-attachments/assets/0d8ce26d-cdaa-4684-9bed-53fc493c616d" width="250"/>

3. Multithreading/concurrency:
### 1
To ensure a smooth and responsive user experience, coroutines were implemented for thread management.
In the case of the PostsCreated screen, all UI rendering is handled by the main thread, while database operations such as inserts and queries are offloaded to the IO Dispatcher, which operates in a separate background thread.
This design not only improves CPU efficiency but also ensures that the UI remains fluid and free from performance bottlenecks caused by heavy I/O operations.
![image](https://github.com/user-attachments/assets/187e687d-b51e-47b0-8e86-e0d1c09f416e)
![image](https://github.com/user-attachments/assets/cffd3962-3a48-4e89-b379-4ddb58925b4f)
## 2
En el archivo FavoritesViewModel.kt se implemento la estrategia de multithreading, utilizando corrutinas de Kotlin con el viewModelScope para ejecutar tareas en segundo plano sin bloquear la interfaz del usuario. Las funciones mostradas se ejecutan en el hilo Dispatchers.IO y los resultados se envian al hilo principal Dispatchers.Main para actualizar el estado observable LiveData. De este modo, se asegura una interfaz fluida mientras las operaciones se realizan en segundo plano.

<img src="https://github.com/user-attachments/assets/1e1c4aef-7270-4db0-8bc5-1e3ef461e6d0" width="250"/>


4. Eventual connectivity:
Since both the post creation function and the post listing screen rely entirely on local storage, the app continues to function correctly even without an internet connection.
In addition, default messages have been implemented across key screens to notify users when the application detects a lack of connectivity.
This ensures a consistent user experience and reinforces the app’s offline-first approach, which is especially useful in environments with unreliable or limited network access.

# 2. Value Proposition:
Propose and justify the value proposition of your app basing on
your implemented features, implemented business questions, proposed revenue
model, and collected data. (This is evaluated in the Wiki)

# 3. Micro-optimization strategies:
Design, implement and justify micro-optimization strategies within
the app. For this you have to first evaluate the performance using the profiling tool
before the micro-optimization implementation, then implement the optimization,
finally use the profiling tool again to test the modified features.

Since you have to show the implementation of micro optimization, you have to show your
code and the results on the profiling tool before implementing the micro-optimization, then
you have to show also snippets of code for the implementation and also the results of the
profiling tool.

**1. Micro-optimizacion de memoria:**
El profile recording muestra que tu aplicación tiene 5,426 clases cargadas con un total de 244,448 instancias en memoria, ocupando aproximadamente 22.4 MB de Native Size y 12.5 MB de Shallow Size. Los datos revelan un uso significativo de buffers nativos (DirectByteBuffer y byte[]), con instancias de hasta 56 KB cada una, lo que sugiere operaciones intensivas de I/O o procesamiento de datos binarios. Además, se observan componentes de Android (como DecorView y LinearLayout) y librerías (OkHttp, Kotlin Reflection) consumiendo memoria. El Retained Size (2.6 MB) indica que hay objetos que retienen memoria indirectamente, pero no se detectan fugas masivas inmediatas. El mayor potencial de optimización está en el manejo de buffers, la reutilización de objetos y la reducción de instancias creadas en operaciones frecuentes.

![image](https://github.com/user-attachments/assets/3117d019-4afb-426a-b784-64329aaba895)

Se optimizo el código original aplicando dos cambios significativos: 1) Se eliminó el LaunchedEffect que actualizaba los favoritos manualmente, ya que es redundante cuando usamos observeAsState, y 2) se agregó una clave única (key = { post.id }) al LazyColumn para mejorar el rendimiento al evitar recomposiciones innecesarias de items. Estos cambios mantienen la misma funcionalidad pero con mejor eficiencia, sin alterar la estructura ni requerir modificaciones en otras partes del código.

![image](https://github.com/user-attachments/assets/7e40ec8e-1716-4109-af61-532794bb0264)


El aumento total en el número de allocations (de 244,448 a 278,372) contrasta con la reducción clara en el consumo de bytes, evidenciando el éxito de la microoptimizacion en el view. Aunque la aplicación generó más objetos en total (posiblemente por mayor uso durante el segundo profiling), los bytes asignados para operaciones críticas (como buffers y arrays) se redujeron significativamente. Esto confirma que los cambios, eliminar el LaunchedEffect innecesario y agregar keys al LazyColumn, optimizaron precisamente el manejo de memoria para datos binarios y estructuras temporales, cumpliendo el objetivo principal. El equilibrio entre más allocations pero menos consumo de bytes refleja una ganancia en eficiencia: la app es ahora más liviana en operaciones costosas, aunque podría mejorarse aún el control de objetos efímeros.

![image](https://github.com/user-attachments/assets/4dccd6cd-1ce2-4ae2-ad49-fa44f136657f)


**2. Micro-optimizacion de telemetry:**



# 4. Implement 2 new business questions.
Para facilidad propongo hacer estas BQ con Firebase Analytics? 