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

### Firebase Test Lab

* Dispositivo: Pixel 5, API 30
* Duración: 5m 6s
* Estado: Correcto
* Advertencias: Usage of non-SDK interfaces

### Mantenimiento

Para mantener las pruebas:

* Actualizar las dependencias periódicamente
* Ajustar tiempos de espera según necesidad
* Agregar nuevos casos de prueba al expandir funcionalidad