# SEMANA 7

**Fecha:** 1-12-2026

> Exposición de las diapositivas por parte de un grupo asignado por el ingeniero.

---

## ¿Qué es un RTOS?

**RTOS** = *Real Time Operating System* = Sistema operativo en tiempo real.

1. **Tareas:** programa en partes.
2. **Prioridades:** un número por tarea.
3. **Planificador.**

### Sistema operativo general vs RTOS

| SO general | RTOS |
|---|---|
| Que todo funcione | Que lo urgente llegue a tiempo, siempre |
| Un poco de tiempo para cada programa | Por prioridades: lo urgente primero |
| No (no determina) | Sí (determinista) |
| Variable | — |

### Superloop / setup
- **Superloop:** todo va en fila.
- `delay` bloquea si presionas el botón en ese momento.
- No es predecible.

### RTOS
- Tareas: cada cosa es una función independiente con su propio bucle.
- Espera sin bloquear.

**FreeRTOS y los dos núcleos.**

---

## Arquitectura RTOS en proyectos

A un programa se le dan turnos a la tarea; además, cada tarea tiene su propio estado para poder ser ejecutada:
- **running**
- **ready**
- **blocked**

### Evitar choques entre tareas
Cuando varias tareas corren dentro del ESP32 surgen dos problemas muy comunes:
- **Colas (Queues):** paso seguro de lecturas entre tareas.
- **Mutex:** protección al compartir un bus (como I2C o SPI).

**Problemas en los buses de datos:** I2C tiene dos buses, entonces con una tarjeta como llave maestra tenemos el acceso libre.

---

## UART

Comunicación serial asíncrona:
- No interviene reloj para dar los ritmos de la comunicación.
- Es punto a punto porque es entre dos dispositivos; si se quiere hacer más, se necesita conectar un multiplexor.
- Tanto el transmisor como el receptor deben estar conectados y definidos a la misma velocidad para que no se genere información basura.
- No se puede mandar más de lo que se puede recibir.

### Cómo viaja un byte
- **TX** = transmite.
- **RX** = recibe.

### 3 UARTs + GPIO Matrix
- GPIO1/3
- GPIO9/10
- GPIO16/17

**¿Para qué se usa?** En GPS, al igual que en los sensores.

**Ventajas y desventajas.**

---

## Interfaz Serial SPI en ESP32

**Qué hace diferente:** el controlador genera el reloj y selecciona al periférico.

**¿Por qué elegir?** Aplicaciones:
- MicroSD
- TFT

**Arquitectura SPI y Chip Select.**

---

## Tierra (GND)

Las tierras deben estar conectadas para que sepan a qué nivel de referencia están; es decir, la tierra es la referencia.

### Transmisor, receptor y buffer
**TX** (transmisor) → **RX** (receptor) → **BUFFER** → **Programa que lee el dato**

---

## El reloj: síncrono frente a asíncrono

- **Síncrono:** hay un cable de reloj; cada tic marca cuándo leer un bit, como una orquesta con director.
- **Asíncrono:** no hay cable de reloj; ambos lados acuerdan la velocidad antes de empezar.

### Baudios y tiempo de bit
$$\text{Tiempo de bit} = \frac{1}{\text{baudios}}$$

**Baudios** = los bits por segundo que viajan.

---

## Punto a punto, bus y direcciones

- **Maestro:** inicia y dirige la comunicación.
- **Esclavo** (también llamado periférico): responde solo cuando le hablan.
- **Dirección:** etiqueta que cada esclavo tiene para poder identificarse con el maestro.

### UART
Se debe acordar la velocidad a la que se va a trabajar. Cuando se está en reposo y no hay comunicación, la línea se queda encendida.

### Declaración de uso de IA
>[!NOTE]
> Para el siguiente resumen se utilizo la herramienta de DeepSek con el objetivo de mejorar la calidad de presentación del resumen mediante el siguiente promt:
> "De acuerdo a los apuntes que te cargue acerca de la semana 7 necesito que me ayudes a pasarlos a un formato Markdown no quiero que aumentes nada al resumen que ya realice solo quiero que me ayudes a corregir las faltas de ortografía y a estructurar el resumen ademas necesito que revises si lo que escribí dentro del resumen tiene lógica y si no quiero que me digas que partes son las que estan mal para poderlas corregir"



