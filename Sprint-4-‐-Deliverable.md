# 1. Fixes from Sprint 2 and Sprint 3:
If you haven’t done it yet, implement all the features from Sprint 2 and 3. If you
have to change or improve any feature because of the feedback that you received
in the oral exam, you should do it

* Funcionalidades del Sprint 2
1. Login feature with firebase authentication
2. Create account using email and password with firebase authentication
3. Reset password with firebase authentication
4. Home View; including search bar, bottom navigation bar, promotional banner and featured products.
5. Discover section; to view all products.
6. Filters for our discover section; for the user to sort and search for colors, sizes, genre, etc.
7. Weather integration (using OpenWeather API); to show the user certain clothes based on the current weather using his location dynamically.
8. Map view (using Google Maps API) to look for nearby used-clothing shops (following our brand purpose).
9. Creating a Post View using the camera of the device.
10. Post detail view.

Propuesta de Milton:
* Si hay funcionalidades fallando, mantener solo lo indispensable:
1. ✅ Login/Register view con firebase authentication
2. ✅ Home view con catalogo de todos productos (¿mezclar home y discover en uno solo?)
3. ✅ Post view para crear un nuevo post
4. ✅ Map view 

En caso de que ya este funcional todo, proseguir a Sprint 4.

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

# 4. Implement 2 new features in your app.
Must have multithreading/concurrency, local storage, caching, eventual connectivity.
Segun la guia, se pueden combinar para que sean 2.

1. ✅ Carrito de compras.
2. ✅ Funcionalidad de comprar sencilla (Boton de "comprar" en el carrito de compras y mensaje de "aceptar/rechazar" al dueño para cada post)

# 5. Implement 2 new views.

1. ✅ Carrito de compras view. Al hacer click en comprar, crear PurchaseRequest y solicitud de compra al dueño.
2. ✅ Profile view. Informacion del usuario. Lista de productos posteados con boton de "aceptar/rechazar" si hay solicitud de compra. Y lista de productos comprados que hayan sido aceptados por el dueño.

# 6. Implement 2 new business questions.
Para facilidad propongo hacer estas BQ con Firebase Analytics? 