---
layout: default
title: Brazo robotico
nav_order: 7
---

# Brazo robotico

En este proyecto de medio semestre, realizado en pareja, diseñamos un brazo robot de **tres grados de libertad y una pinza**. El diseño se preparó para fabricar la estructura con corte láser en MDF de **3 mm**. Para el proyecto se utilizaron cuatro servomotores SG90, dentro del rango de cuatro a seis motores indicado por el profesor.

## Requisitos del proyecto

- Estructura fabricada en MDF de 3 mm mediante corte láser.
- Brazo con tres grados de libertad y una pinza.
- Cuatro servomotores SG90, controlados con Arduino y cuatro potenciómetros.
- Largo menor a 30 cm; el profesor recomendó aproximadamente 20 cm.
- Pinza capaz de sujetar una pelota de 6 cm de diámetro.
- Planos con cotas y dimensiones de las piezas, hechos en SolidWorks u otro programa CAD.

## Diseño de las piezas

Modelamos las piezas del brazo y las acomodamos en el programa de diseño para prepararlas para el corte. El diseño muestra la base, los eslabones, los soportes de los servos y las piezas de la pinza.

![Diseño de la pinza]({{ '/DISEÑODEPINZA.jpeg' | relative_url }})

![Diseño de las piezas del brazo]({{ '/DISEÑODEPIEZAS.jpeg' | relative_url }})


## Vista del diseño

![Vista de las piezas sin cortar]({{ '/VISTADEPIEZASSIN.jpeg' | relative_url }}) 

## Corte láser

![Vista de las piezas cortadas]({{ '/VISTADEPIEZASCOR.jpeg' | relative_url }}) 


## Brazo ensamblado

<video controls width="100%">
  <source src="{{ '/VIDEOBRAZO.mp4' | relative_url }}" type="video/mp4">
  Tu navegador no puede reproducir este video.
</video>


## Fabricación

1. Dibujamos las piezas con sus orificios y uniones.
2. Verificamos que las medidas fueran adecuadas para MDF de 3 mm y que el brazo respetara el tamaño solicitado.
3. Acomodamos las piezas en el área de corte láser.
4. Cortamos las piezas en MDF y revisamos que los orificios y ensambles quedaran libres de residuos.

## Evaluación solicitada

Para obtener 9, la pinza debía tomar una pelota y sostenerla durante 5 segundos usando los potenciómetros, con video de evidencia. Para obtener 10, tres equipos debían pasarse la pelota sin dejarla caer y sostenerla 5 segundos en cada robot. Estos puntos son los criterios del proyecto; el resultado de nuestras pruebas se documenta en la Semana 5.

<video controls width="100%">
  <source src="{{ '/VIDEOFINALBRAZO.mp4' | relative_url }}" type="video/mp4">
  Tu navegador no puede reproducir este video.
</video>
