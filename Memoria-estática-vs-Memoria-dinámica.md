# Memoria Estática

* Se almacena en un espacio llamado **Stack**
* El manejo de memoria ocurre de manera automática (el espacio se reserva y se libera)
* Los datos almacenados en el Stack, estarán disponibles en el scope donde se declararon
* El tamaño de memoria se conoce en tiempo de compilación
* Se la utiliza cuando generalmente son programas chicos y se conoce el tamaño de memoria que se utilizará

# Memoria Dinámica

* Se almacena en un espacio llamado **Heap**
* El programador se encarga de almacenar y liberar el espacio de memoria que utilice
* Los datos almacenados en el Heap, estarán disponibles durante toda la ejecución
* El tamaño de memoria se asigna en tiempo de ejecución
* Se utiliza cuando se desconoce el tamaño a utilizar, generalmente en proyectos grandes (Por ej: lista de pacientes que se desconoce la cantidad de los mismos)
