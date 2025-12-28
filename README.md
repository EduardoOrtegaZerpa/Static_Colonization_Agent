# Simulación de Dinámica de Plantas Multiagente (NetLogo)

Este proyecto implementa un **modelo multiagente ecológico** en NetLogo para simular el crecimiento, la competencia y la reproducción de plantas sobre un entorno espacial con **recursos limitados**.


## Agentes del modelo

### Plantas
Modeladas como tortugas, representan individuos vegetales que interactúan localmente.

**Atributos:**
- Energía  
- Edad  
- Tamaño proporcional a la energía  

### Entorno (suelo)
Modelado mediante parches con recursos variables.

**Atributos del suelo:**
- Nutrientes  
- Humedad  
- Ocupación (presencia de planta)  


## Dinámica de la simulación

En cada *tick*:
- El suelo regenera nutrientes.
- Las plantas crecen según los recursos disponibles.
- Se produce competencia con plantas vecinas.
- Las plantas se reproducen si superan un umbral energético.
- Las plantas mueren por falta de energía o edad.


## Visualización

- Plantas representadas como círculos verdes.
- Tamaño dependiente de la energía.
- Suelo coloreado según la cantidad de nutrientes.


## Parámetros configurables

- Nutrientes máximos  
- Tasa de regeneración  
- Energía inicial  
- Intensidad de competencia  
- Umbral de reproducción  
- Edad máxima  


## Objetivo

Analizar cómo los factores ambientales y biológicos influyen en la **colonización del espacio**, la **dinámica poblacional** y la **estabilidad del sistema**.
