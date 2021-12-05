## Microoptimizaciones

Una micro optimización es un cambio que se hace a nivel de código y, en particular, en un número reducido de líneas de código con el objetivo de mejorar el desempeño de un sistema.



|Tipo de Micro optimización             |Archivo              | Línea de código                      |Explicación| Soporte|
|-------|--------------------|-----------------------------|--------|---|
|Usar tipos y estructuras de datos que sean amigables con el consumo de memoria |Albeiro Cuadrado    | a.cuadrado@uniandes.edu.co   |nada ||
|Eliminar recursos gráficos y de texto, librerías y código no usado en la aplicación |Giovanny Briceño  | g.briceno@uniandes.edu.co    | nada ||
|Evitar el uso de objetos innecesarios como, por ejemplo, los objetos que se declaran dentro de los ciclos |ServiceAdapter.kt , ServiceAdapterColeccionista.kt, ServiceAdapterMusico.kt       | En las funciones getAlbums(), getTracks() de la clase ServiceAdapter.kt En las funciones getColeccionistas() de la clase ServiceAdapterColeccionista.kt, en la función getMusicos(), getAlbums(idMusico: Int) de la clase ServiceAdapterMusico.kt    |Las variables de fecha e item se ubicaron fuera de los ciclos con el fin de no crear por cada iteración las variables y ocupar memoria con creación de objetos  |![micro1](https://user-images.githubusercontent.com/78285052/144759470-7b5004d1-c5f8-4845-8737-cd923243b346.png) ![micro2](https://user-images.githubusercontent.com/78285052/144759519-ee191245-f399-4851-b392-40b5d6f9cbc9.png)![micro3](https://user-images.githubusercontent.com/78285052/144759531-6f560f4d-605d-473e-b426-82556d7653bf.png) | 
|Preferir el uso de ciclos indexados en vez de ciclos con iteradores o de tipo forEach |ServiceAdapter.kt , ServiceAdapterColeccionista.kt, ServiceAdapterMusico.kt          | En las funciones getAlbums(), getTracks() de la clase ServiceAdapter.kt En las funciones getColeccionistas() de la clase ServiceAdapterColeccionista.kt, en la función getMusicos(), getAlbums(idMusico: Int) de la clase ServiceAdapterMusico.kt    |Se utilizan ciclos  indexados que permiten  mayor rendimiento | |
