# 1) Modifications to Sprint 2 functionalities:

# 2) Eventual connectivity strategies:

# 3) New business questions implemented:
## a) Business question 1:
## b) Business question 2:

# 4) Multithreading / concurrency strategy:
Multithreading: thread principal se encarga de pintar la interfaz, y los threads secundarios se encargan de hacer peticiones a las bases de datos.


# 5) Local storage strategy:
        Local storage: persistir las Imágenes de los productos publicados por el cliente, y guardar un borrador de la publicación. En caso de que falle la publicación por algún error de conectividad, el cliente no perderá el progreso.

# 6) Eventual connectivity strategies:
        Eventual connectivity: Mensaje de error de conexiónen las páginas. Se muestra en caché lo que ya se tiene. En la pantalla de crear publicación, en caso de que falle la conexión, guardar la publicación en cola, notificar al usuario y esperar a que haya nueva conexión para enviarla.

# 7) Caching strategy:
        Cache temporal: guardar las primeras publicaciones mostradas en el home y en el discover en caso de que se pierda conexión.
