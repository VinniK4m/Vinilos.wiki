# Pruebas sprint 2
## Documento Estrategia de pruebas 

- El documento de la estrategia de pruebas se puede [Ver aquí](https://uniandes-my.sharepoint.com/:w:/g/personal/j_acevedob_uniandes_edu_co/EQHrNSGgWDNCg5QQFy7l45EBZmjS3j1mBRja413CH5IVhg?e=xVt6cP)

- El documento con el listado de pruebas se ver dando clic en
[Inventario Pruebas Manuales.xlsx](https://uniandes-my.sharepoint.com/:x:/g/personal/j_acevedob_uniandes_edu_co/EcFDxxL0Gf1BpLT114cL1jEB5pR_Y4nxznsev9YJUijI9w?e=SYoH7e)

## Ejecuciones 
- Configuración y ejecución de las pruebas Espresso [ver video](https://www.dropbox.com/s/wqecha7xvzhm2p1/PruebasHU.mp4?dl=0)


## Pruebas de perfilamiento y reconocimiento con Monkey y Firebase Testlab

 - En el siguiente enlace se muestra las pruebas de perfilamiento y reconocimiento usando Monkey y Firebase Testlab. Enlace al video haciendo clic [aquí](https://www.dropbox.com/s/9590ejx8uj6joqc/Pruebas%20Calidad.mp4?dl=0)

### Para la realización de las  micro optimizaciones se ejecuto el analizador de código estático Inspect Code de Android Studio. Se siguen las recomendaciones que el genera como:
1. Eliminación de importación librerías no usadas 
2. Se uso el patrón de diseño de simultaneidad que son las corrutinas y que permitiendo simplificar el código que ejecuta peticiones asíncronas en los servicesadapter coleccionista, musico y album
3. Se cambia el valor estático de los text y se asigna al archivo string.xml, para ser asignado dinámicamente.
4. Se eliminaron recursos no utilizados.
5. Se realizo caching de los imágenes asociadas a las historias de usuario listar álbum y musico.
