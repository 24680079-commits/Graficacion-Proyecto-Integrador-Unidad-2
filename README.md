# Graficacion-Proyecto-Integrador-Unidad-2

# 🦁 Walk Cycle Frame by Frame en Blender

##  Descripción del proyecto

Este proyecto consiste en la creación de una animación de tipo **walk cycle** (ciclo de caminata) utilizando la técnica de **animación cuadro por cuadro (frame by frame)**.

A diferencia de otros métodos automatizados, esta animación fue realizada manualmente, construyendo cada pose del personaje de forma individual y organizándolas en secuencia dentro de la línea de tiempo.

---

##  Objetivo

Desarrollar un ciclo de caminata funcional comprendiendo:

* La construcción del movimiento a partir de poses clave
* La continuidad entre frames
* La repetición cíclica (loop) de la animación

---

##  Software utilizado

* Blender 4.5.6 LTS
* Herramienta: Grease Pencil (animación 2D)

---

##  Metodología de trabajo

### 1. Construcción de guía de poses

Se diseñó una secuencia de **8 poses clave** basada en el movimiento natural de un cuadrúpedo (león simplificado).

Estas poses representan las fases principales del ciclo:

* Contacto
* Compresión (bajada)
* Transición (paso medio)
* Extensión (subida)

Posteriormente, el ciclo se repite con las extremidades opuestas.

---

### 2. Animación frame por frame

La animación no fue generada automáticamente, sino construida mediante el siguiente proceso:

1. Se dibuja una pose en un frame específico
2. Se avanza en la línea de tiempo
3. Se dibuja la siguiente pose tomando como referencia la anterior
4. Se repite el proceso hasta completar la secuencia

Cada dibujo corresponde a un frame distinto, lo que permite controlar completamente el movimiento.

---

### 3. Uso de Onion Skin

Se utilizó la herramienta **Onion Skin** para visualizar frames anteriores y posteriores, lo que permitió:

* Mantener proporciones consistentes
* Asegurar continuidad en el movimiento
* Evitar saltos bruscos entre poses

---

### 4. Construcción del ciclo (loop)

Una vez completadas las 8 poses:

* Se organizan en la línea de tiempo con intervalos regulares
* Se repite la secuencia asegurando que el último frame conecte con el primero
* Se prueba la animación en reproducción continua

Esto permite generar un ciclo fluido sin cortes visibles.

---

### 5. Principios aplicados

Durante la animación se aplicaron principios básicos de animación:

* **Timing:** distribución de los frames en el tiempo
* **Spacing:** distancia entre poses
* **Arcos de movimiento:** trayectorias naturales
* **Movimiento secundario:** cola y ligera oscilación del cuerpo

---

##  Resultados

###  Guía de poses

<img width="1024" height="1536" alt="Leon_Animation" src="https://github.com/user-attachments/assets/5c3c3b3c-2f94-4dc9-ada6-f67a72e3fa35" />

###  Animación final


https://github.com/user-attachments/assets/4339430a-f281-4cb0-bf21-cd82175aad46

---

## Observaciones


El proceso manual permite mayor control sobre el movimiento, pero requiere atención en:

* La coherencia entre frames
* La estabilidad del volumen del personaje
* La sincronización entre extremidades

---

## Conclusión

La animación frame por frame permite entender profundamente cómo se construye el movimiento desde cero.
El desarrollo de este walk cycle demuestra la importancia de las poses clave y su correcta transición para lograr una animación fluida y repetible.

---

##  Autor

* Noel Castillo Villanueva
