# 1) Modifications to Sprint 2 functionalities:

After a thorough revision, all the functionalities are working correctly.

- Login feature with firebase authentication
- Create account using email and password with firebase authentication
- Reset password with firebase authentication
- Home View; including search bar, bottom navigation bar, promotional banner and featured products.
- Discover section; to view all products.
- Filters for our discover section; for the user to sort and search for colors, sizes, genre, etc.
- Weather integration (using OpenWeather API); to show the user certain clothes based on the current weather using his location dynamically.
- Map view (using Google Maps API) to look for nearby used-clothing shops (following our brand purpose).
- Creating a Post View using the camera of the device.
- Post detail view.

Other features:
a. FastAPI Backend integration with PostgreSQL database.
b. PostgreSQL database deployed in Supabase.
c. Analytics pipeline in the analytics repo with processing and visualization in Microsoft's PowerBI.



# 2) Eventual connectivity strategies:

# 3) New business questions implemented:
## a) Business question 1:
## b) Business question 2:

# 4) Multithreading / concurrency strategy:
Multithreading: thread principal se encarga de pintar la interfaz, y los threads secundarios se encargan de hacer peticiones a las bases de datos.

![image](https://github.com/user-attachments/assets/25a02109-6ecf-48a2-936b-acc6d2291f9e)



# 5) Local storage strategy:
Local storage: persistir las Imágenes de los productos publicados por el cliente, y guardar un borrador de la publicación. En caso de que falle la publicación por algún error de conectividad, el cliente no perderá el progreso.

# 6) Eventual connectivity strategies:
Eventual connectivity: Mensaje de error de conexiónen las páginas. Se muestra en caché lo que ya se tiene. En la pantalla de crear publicación, en caso de que falle la conexión, guardar la publicación en cola, notificar al usuario y esperar a que haya nueva conexión para enviarla.

Se implementaron avisos de error de conexión en las funcionalidades.

![image](https://github.com/user-attachments/assets/deb3d464-f697-4b06-8ee9-7e2433dd8bcc)

![image](https://github.com/user-attachments/assets/271ac4a5-b103-4f66-a2c0-cd21ee1519d3)




# 7) Caching strategy:
Cache temporal: guardar las primeras publicaciones mostradas en el home y en el discover en caso de que se pierda conexión.

![image](https://github.com/user-attachments/assets/c5af996f-b045-46aa-a9d8-7a9bd546ce1e)


![image](https://github.com/user-attachments/assets/69a36ccc-2a32-40c2-89d5-7b7ca54ba3b1)


# 8) Ethics video:

https://github.com/user-attachments/assets/e5a30b60-a4a3-41db-ab5f-bf91980d5acc

