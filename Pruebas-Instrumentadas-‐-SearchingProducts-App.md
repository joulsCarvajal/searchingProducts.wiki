# Pruebas Instrumentadas - SearchingProducts App

## Configuración, dependencias Necesarias

* androidTestImplementation 'androidx.test:runner:1.5.2'
* androidTestImplementation 'androidx.test:rules:1.5.0'
* androidTestImplementation 'androidx.test.espresso:espresso-core:3.5.1'
* androidTestImplementation 'androidx.test.espresso:espresso-contrib:3.5.1'
* androidTestImplementation 'androidx.test.ext:junit:1.1.5'

## Clase de Prueba Principal

La clase AppFlowTest contiene pruebas instrumentadas que verifican el flujo principal de la aplicación:

<img width="727" alt="image" src="https://github.com/user-attachments/assets/37224f6b-5d35-4b17-a61f-1779f4e8f230" />

## Ejecución de Pruebas

### Localmente

1. Abrir Android Studio
2. Hacer clic derecho en la clase de prueba
3. Seleccionar "Run AppFlowTest"

### En Firebase Test Lab

1. Generar APKs:
    ./gradlew assembleDebug assembleAndroidTest
2. Subir a Firebase Test Lab a través de la consola
3. Seleccionar dispositivo (ej: Pixel 5, API 30)
4. Revisar resultados en la consola de Firebase

## Resultados

### Pruebas Locales

* Tiempo de ejecución: ~15.982ms
* Cobertura: Flujo principal de búsqueda

### Pruebas en Firebase

Las pruebas realizadas en Firebase para el APK de la aplicación SearchingProducts han sido exitosas. Esto confirma que la aplicación funciona correctamente y cumple con los estándares de calidad establecidos. A continuación, comparto una imagen que evidencia el correcto desempeño de la APK en las pruebas realizadas:

* Dispositivo: Pixel 5, API 30
* Duración: 5m 6s
* Estado: Correcto
* Advertencias: Usage of non-SDK interfaces

**Estadísticas de rastreo**
* Acciones 141
* Actividades 1
* Pantallas 28

<img width="1442" alt="image" src="https://github.com/user-attachments/assets/77e4eaa1-753c-4a8d-892c-b96f282d4b03" />

![web-build_20250127_29ln_redfin-30-en_US-portrait_artifacts_output_sitemap](https://github.com/user-attachments/assets/535940c5-4376-4ccc-a12e-fbdbab64ad90)

## Algunas capturas de pantalla 

![web-build_20250127_29ln_redfin-30-en_US-portrait_artifacts_18](https://github.com/user-attachments/assets/a4aa5e7b-342e-46eb-91da-541b13d95128)
![web-build_20250127_29ln_redfin-30-en_US-portrait_artifacts_23](https://github.com/user-attachments/assets/61e8ade2-4807-4732-bbd3-7920047544df)
![web-build_20250127_29ln_redfin-30-en_US-portrait_artifacts_21](https://github.com/user-attachments/assets/e5b4e81c-b6cf-4db1-bdbb-1eed150caab3)
![web-build_20250127_29ln_redfin-30-en_US-portrait_artifacts_5](https://github.com/user-attachments/assets/bbe7bdb7-0f71-4621-855b-42d25f8677e0)
![web-build_20250127_29ln_redfin-30-en_US-portrait_artifacts_4](https://github.com/user-attachments/assets/3e4cefa7-b9ff-40c7-ac8b-af168fba698a)
![web-build_20250127_29ln_redfin-30-en_US-portrait_artifacts_3](https://github.com/user-attachments/assets/2ded8de3-2ed2-4c19-8033-bd962ef08609)
![web-build_20250127_29ln_redfin-30-en_US-portrait_artifacts_1](https://github.com/user-attachments/assets/67405da1-b64e-4d98-85ea-56d2c3a9e25f)

## Video pruebas Prueba Robo, Pixel 5, nivel de API 30

[Link del video](https://youtu.be/9Yx8hn6ZRd8)

### Mantenimiento

Para mantener las pruebas:

* Actualizar las dependencias periódicamente
* Ajustar tiempos de espera según necesidad
* Agregar nuevos casos de prueba al expandir funcionalidad

