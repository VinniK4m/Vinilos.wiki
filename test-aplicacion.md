### Pruebas sprint 2
#### Documento Estrategia de pruebas 

- El documento de la estrategia de pruebas se puede [Ver aquí](https://github.com/VinniK4m/Vinilos/files/7450534/Estrategia.de.pruebas.vinilos.version.02.docx)

- El documento con el listado de pruebas se ver dando clic en
[Inventario Pruebas Manuales.xlsx](https://github.com/VinniK4m/Vinilos/files/7493849/Inventario.Pruebas.Manuales.xlsx)

##### Ejecuciones 
- Configuración y ejecución de las pruebas Espresso [ver video](https://www.dropbox.com/s/wqecha7xvzhm2p1/PruebasHU.mp4?dl=0)


##### Pruebas de perfilamiento y reconocimiento con Monkey y Firebase Testlab

 - En el siguiente enlace se muestra las pruebas de perfilamiento y reconocimiento usando Monkey y Firebase Testlab. Enlace al video haciendo clic [aquí](https://www.dropbox.com/s/9590ejx8uj6joqc/Pruebas%20Calidad.mp4?dl=0)
- Para la realización de las  micro optimizaciones se ejecuto el analizador de código estático Inspect Code de Android Studio. Se siguen las recomendaciones que el genera como:
1. Eliminación de importación librerías no usadas 
2. Se uso el patrón de diseño de simultaneidad que son las corrutinas y que permitiendo simplificar el código que ejecuta peticiones asíncronas en los servicesadapter coleccionista, musico y album
3. Se cambia el valor estático de los text y se asigna al archivo string.xml, para ser asignado dinámicamente.
4. Se eliminaron recursos no utilizados.
5. Se realizo caching de los imágenes asociadas a las historias de usuario listar álbum y musico.
