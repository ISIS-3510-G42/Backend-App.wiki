

Actividades de sprint 3:

    Proponer en la Wiki soluciones de conectividad eventual.

    Implementar 2 Business Questions y conectarlas con el analytics engine.

    Implementar estrategias:

        Multithreading: thread principal se encarga de pintar la interfaz, y los threads secundarios se encargan de hacer peticiones a las bases de datos.

        Local storage: persistir las Imágenes de los productos publicados por el cliente, y guardar un borrador de la publicación. En caso de que falle la publicación por algún error de conectividad, el cliente no perderá el progreso.

        Eventual connectivity: Mensaje de error de conexiónen las páginas. Se muestra en caché lo que ya se tiene. En la pantalla de crear publicación, en caso de que falle la conexión, guardar la publicación en cola, notificar al usuario y esperar a que haya nueva conexión para enviarla.

        Cache temporal: guardar las primeras publicaciones mostradas en el home y en el discover en caso de que se pierda conexión.

    Sabes explicar estrategias de local storage, eventual connectivity, cachin, multi-threading.

    Documentar todo en la wiki: features, business questions, and streategies: eventual connectivity, local storage, multi-threading, caching.

