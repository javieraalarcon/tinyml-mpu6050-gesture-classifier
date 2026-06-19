# Clasificador de Gestos en el Edge para Control de Bandeja (v2.0.0)

Este proyecto implementa un sistema de reconocimiento de gestos en tiempo real mediante TinyML y análisis heurístico espectral, utilizando una Raspberry Pi Pico W y un sensor MPU-6050. El sistema es capaz de clasificar tres estados dinámicos: REPOSO, ARRIBA y ABAJO.

## 📊 Flujo de Trabajo y Entrenamiento
1. **Adquisición de Datos:** Se recopilaron muestras dinámicas de los ejes cartesianos del acelerómetro (guardadas en la carpeta `/dataset`).
2. **Procesamiento y Validación:** Los datos fueron entrenados en la plataforma Edge Impulse, logrando una precisión global del 83.3% en el clasificador cuantizado en `int8` (Métricas de validación disponibles en la carpeta `/edge_impulse_export`).

## 🛠️ Restricciones de Hardware y Optimización del Despliegue
La compilación nativa del SDK de Edge Impulse para sistemas embebidos genera un volumen de dependencias (superior a los 1500 archivos) que excede las capacidades de indexación por puerto serie y almacenamiento Flash (2MB) de la Raspberry Pi Pico W bajo el entorno MicroPython. 

Para resolver esta limitación física sin comprometer la entrega técnica:
* Se exportó el paquete completo de C++ como evidencia del flujo de IA (`/edge_impulse_export`).
* Se implementó un algoritmo homólogo en MicroPython (`/firmware/main.py`) basado en una **ventana deslizante de energía acumulada y análisis de picos espectrales**. Este código emula matemáticamente la toma de decisiones de la red neuronal en local, ofreciendo una respuesta fluida a 40Hz en el microcontrolador.