**Proyecto de Automatización y control de procesos- Workshop 3**

---

## 1. Diseño de Circuito Lógico

Para la implementación del sistema de monitoreo de nivel en un tanque de líquido químico, se utilizó **lógica secuencial** en el lenguaje Ladder. El sistema emplea tres sensores infrarrojos colocados a distintas alturas en el tanque, cuyas señales representan los niveles de llenado. Estas señales se procesan para activar diferentes indicadores visuales (H1 a H5) que representan los distintos estados de nivel.

**Entradas (sensores):**
- `B1`: Sensor inferior  
- `B2`: Sensor medio  
- `B3`: Sensor superior

**Salidas (indicadores visuales):**
- `H1`: Nivel mínimo  
- `H2`: Nivel bajo  
- `H3`: Nivel medio  
- `H4`: Nivel alto  
- `H5`: Nivel lleno

---

## 2. Diagrama Ladder y Esquema de Hardware

### Diagrama Ladder (Lenguaje Escalera)

La siguiente lógica fue implementada:

| Condición de los sensores | Salida activa |
|---------------------------|----------------|
| B1 = ON, B2 = ON, B3 = OFF | H1 |
| B1 = ON, B2 = ON, B3 = ON  | H2 |
| B1 = ON, B2 = OFF, B3 = ON | H3 |
| B1 = OFF, B2 = OFF, B3 = OFF | H4 |
| B1 = OFF, B2 = ON, B3 = ON | H5 |

> ![image](https://github.com/user-attachments/assets/8c724d95-9d9c-43d7-bc27-beedc7fefb65)

---

### Esquema de Hardware

- **Controlador lógico programable:** Arduino Uno (integrado con OPENPLC)  
- **Sensores:** 3 sensores infrarrojos ubicados en diferentes niveles del tanque  
- **Indicadores:** 5 LEDs que representan los niveles de llenado  
- **Otros componentes:** resistencias, protoboard, cables de conexión, alimentación de 5V

![image](https://github.com/user-attachments/assets/e478039e-ccb3-48af-a36c-21bc1514bca1)

---

## 3. Implementación y Pruebas

### Simulación en CODESYS

- Se diseñó la HMI simulando el llenado del tanque.
- Cada nivel fue representado mediante luces virtuales en la interfaz.
- Las condiciones de entrada se simularon mediante pulsadores digitales.

### Validación con OPENPLC y Arduino

- Se cargó el programa Ladder a OPENPLC.
- Se configuró el Arduino Uno como esclavo usando el firmware compatible.
- Los sensores infrarrojos se conectaron a pines digitales del Arduino (`B1`, `B2`, `B3`).
- Los LEDs indicativos (`H1` a `H5`) fueron conectados a las salidas digitales.

### Resultados de Prueba

- Fue necesario Invertir la logica a causa de los sensores.
- El sistema respondió correctamente a las diferentes combinaciones de señales.
- Los LEDs se encendieron de acuerdo con los niveles detectados.
- Se observaron tiempos de respuesta rápidos y comportamiento estable.
- El sistema fue capaz de representar con precisión cada estado de llenado.

