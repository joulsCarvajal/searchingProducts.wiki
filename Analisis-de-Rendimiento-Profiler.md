# Análisis de Rendimiento - SearchingProducts App

## Resumen General

* Total de Clases: 2,113
* Memory Leaks: 0
* Total de Objetos: 97,735
* Tamaño Nativo: 147,776 bytes
* Tamaño Shallow: 13,980,661 bytes
* Tamaño Retenido: 3,284,227 bytes

## _Principales Consumidores de Memoria_

### Componentes UI

**MaterialTextView**

* Allocaciones: 74
* Memoria Retenida: 8,692 bytes
* Observación: Alto número de instancias para textos


**MaterialCardView**

* Allocaciones: 34
* Memoria Retenida: 8,160 bytes
* Usado para las tarjetas de categorías


**SearchView**

* Allocaciones: 1
* Memoria Retenida: 8,382 bytes
* Principal componente de búsqueda

## Componentes de Sistema

**ResourcesImpl**

* Allocaciones: 2
* Memoria Retenida: 596,811 bytes
* Mayor consumidor de memoria del sistema


**FinalizerReference**

* Allocaciones: 5,491
* Memoria Retenida: 213,024 bytes
* Segundo mayor consumidor

## Componentes de Red

**Huffman y Http2**

* Memoria Retenida Combinada: ~33,860 bytes
* Utilizados para comunicación de red

# Conclusión
### La aplicación muestra un uso de memoria saludable con:

1. Ausencia de memory leaks
2. Uso eficiente de componentes UI
3. Manejo adecuado de recursos de red

<img width="1470" alt="image" src="https://github.com/user-attachments/assets/5df9b3a1-0680-4927-a88d-677942de53b7" />
