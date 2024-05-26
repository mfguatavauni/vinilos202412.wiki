## Evidencias de las reuniones

* [Semana 7](https://youtu.be/aRJ1y1V7jCc)
* [Semana 8](https://youtu.be/XenLchqXFBs)

## APK

[Vínculo](https://uniandes-my.sharepoint.com/:u:/g/personal/j_pardog_uniandes_edu_co/EcafOaoc1FhLpJLVVyFoafkBgNLf9V1oMDrFHSqqHyfqGA?e=9xSGh6)
Recuerde previamente iniciar sesión con una cuenta UniAndes.

## Historias de Usuario

* [S3 Documento de arquitectura](#Arquitectura)
* [S3 Estrategia de pruebas](#Estrategia-de-pruebas)
* [S3 Artefactos de pruebas](#Artefactos-de-pruebas)
* [S3 Codigo fuente](https://github.com/mfguatavauni/vinilos202412)
* [S3 Reflexión de velocidad la iteración](#Reflexión-velocidad-de-la-iteración)

### Arquitectura

A continuación, se presenta algunos diagramas de arquitectura que permiten identificar algunas decisiones de diseño y la estructura de la aplicacción desde algunos puntos de vista.

#### Diagrama de Clases

![image](https://github.com/mfguatavauni/vinilos202412/assets/142058726/ee779222-760b-4bf9-9648-2720ba221dc6)

#### Diagrama de Paquetes

![diagrama de paquetes_Sprint3](https://github.com/mfguatavauni/vinilos202412/assets/143090482/b3f2640d-5cee-44e4-9b16-7cf9b6749e29)

#### Modelo de Componentes
![Diagrama CC Vinilos](https://github.com/mfguatavauni/vinilos202412/assets/142758558/76a35775-8230-4b64-8d01-5ec83a3944f0)

#### Modelo de GUI
![Modelo GUI Vinilos](https://github.com/mfguatavauni/vinilos202412/assets/142758558/2f3f8c11-51d0-4d42-a81a-5948c03511b8)

### Estrategia de pruebas
Para el caso de la estrategia de pruebas, se realizó una distribución y asignación de recursos y esfuerzos para la aplicación de pruebas E2E manuales y pruebas automatizadas haciendo uso de APIs de automatización, el documento lo podrá visualizar en el siguiente enlace:

https://uniandes-my.sharepoint.com/:w:/g/personal/j_pardog_uniandes_edu_co/ERLmcMbLEQxBgPpA9Wy8xZ8BjEtqjlL9Izy2JFLo5NfWUQ?e=r2V5f3

Recuerde previamente iniciar sesión con una cuenta UniAndes.

### Artefactos de pruebas
Para el caso de los artefactos de prueba, se documentaron los escenarios de pruebas E2E manuales y automatizados a través de una matriz; con la ejecución de estos escenarios de prueba pudimos identificar algunos issues que fueron reportados en JIRA, estos issues también se encuentran relacionados en la matriz junto con el vídeo de evidencia de la ejecución y reusltados de la prueba. Dicha matriz la pueden encontrar en:

https://uniandes-my.sharepoint.com/:x:/g/personal/j_pardog_uniandes_edu_co/EZosR-7gj1BNllnNTNfAwE0BCgXsr7xWc2cbAX4R5dgKEQ?e=yZ7b38

Recuerde previamente iniciar sesión con una cuenta UniAndes.

El listado de pruebas contiene evidencias de la ejecución de pruebas construidas mediante APIs de automatización, para lo cual se comparte enlaces directos a los archivos de script de pruebas con Espresso.

* [Script 1 - RecyclerViewItemCountAssertion.java](https://uniandes-my.sharepoint.com/:u:/g/personal/j_pardog_uniandes_edu_co/EQGGzKlQZtVKgK9mFDkKy6IBESgwvP2nnO-8F7YxkOUiRw?e=qfvzzh)

* [Script 2 - CatalogoAlbumesTest.java](https://uniandes-my.sharepoint.com/:u:/g/personal/j_pardog_uniandes_edu_co/EfiZ-d8EkfRAkhT4YMMy_fsBjJpdyEdH4LF1OBFwCKhDfA?e=gf6Nbg)

* [Script 3 - CrearAlbumTest.java](https://uniandes-my.sharepoint.com/:u:/g/personal/j_pardog_uniandes_edu_co/ERcmIgqc_19Pq6LTi4dbdqMBs7C82UOKFlqutld7fSBPMw?e=uuux74)

* [Script 4 - DetalleAlbumActivityTest.java](https://uniandes-my.sharepoint.com/:u:/g/personal/j_pardog_uniandes_edu_co/EYfe_C6fMTtEl_or69QOLRcBkW97ulEvLaFK6-wtrZUk2A?e=IGAYrR)

* [Script 5 - CatalogoBandasTest.java](https://uniandes-my.sharepoint.com/:u:/g/personal/j_pardog_uniandes_edu_co/ERefB2Vh3s5Nv2zVjYh2lRUBsglnYdwJ1hMfdCH2feiJxQ?e=9pyKzV)

* [Script 6 - CatalogoColeccionistasTest.java](https://uniandes-my.sharepoint.com/:u:/g/personal/j_pardog_uniandes_edu_co/EfiZ-d8EkfRAkhT4YMMy_fsBhTAuPyR_EW5FeJrWK8woBg?e=r5egxk)

### Pruebas de fragmentación en dispositivos fisicos y virtuales

Para el caso se realizó la pruebas en dos dispositivos fisicos sin presentar novedades en su funcionamiento. (Recuerde previamente iniciar sesión con una cuenta UniAndes)

1. Xiaomi Mi-A3
https://uniandes-my.sharepoint.com/:v:/g/personal/j_pardog_uniandes_edu_co/EYTbjEdBulhBhi4uXaL7LbMBZSDKklWHCVrNnpEM4r2Q6Q?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=NvZxDu

2. Vivo 25e
https://uniandes-my.sharepoint.com/:v:/g/personal/j_pardog_uniandes_edu_co/EahaCDyKFTdGon84jFzmi2YBg1cZC5sAA8f1SIN77dxNAQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=XjIdBc

3. Motorola g100
https://uniandes-my.sharepoint.com/:v:/g/personal/j_pardog_uniandes_edu_co/ET4fcNdXzc1DsBhC2TpfYigBSaG0NkTFtyCYdxJubq8u0w?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=cMXgu8

## Reflexión velocidad de la iteración

De acuerdo a la gráfica se logra identificar que hubo un trabajo constante entre los miembros del grupo para alcanzar el objetivo de los puntos de historia de usuarios estimados; sin embargo, hubo falencias en la actualización del estado de las actividades lo cual se realizó de manera posterior y no en tiempo real. Adicionalmente, las HU se dividen en tareas que fueron estimadas, pero, a nivel del tablero únicamente se visualiza para movimiento las HU, no las tareas, tema que dificulta ver el progreso de lass actividades en la linea de tiempo ya que hasta que se complete la HU se ve el movimiento a nivel del panel.

![BurndowChart](https://github.com/mfguatavauni/vinilos202412/assets/142758558/8c8e5a56-f14b-4bc9-ac3c-f8c78d63a39a)


## Perfilamiento

Se realiza el siguiente análisis comparativo con los perfilamientos realizados sobre la app:  
[Ver documento](https://uniandes-my.sharepoint.com/:w:/g/personal/j_pardog_uniandes_edu_co/ESjsfI9q1D1KiYcbemN1LEoB_-xBF9VHBXL4bwA8HU89CA?e=YvBtbh)

## Análisis de código Lint
## Rama: Feature Ajustes-Lint

![image](https://github.com/mfguatavauni/vinilos202412/assets/142179438/6eeddc15-8473-45c1-b491-16d33b5a45a0)

## Micro Optimizaciones realizadas para priorizar el performance
* Se revisan los 23 warning de performance
* Validacion de ingreso contra los binding eliminando la necesidad de variables intermedias
* Se elemininan recursos no utilizados en imágenes
* Se adicionan recomendaciones de navegabilidad
* Se manejan todos los textos y colores desde values
* Se eliminan layout anidados
* Se eliminan mensajes “hardCode”

## Informe Accessibility Scanner
* Se ejecuta sobre el dispositivo Xiomi M8 lite
* Se realiza la navegación sobre todo el app
* Se identifican las mejoras propuestas por el app

[Ver informe](https://github.com/mfguatavauni/vinilos202412/wiki/Informe-Accessibility-Scanner)


## Retrospectiva

* [Vínculo](https://youtu.be/4yut4PRZwos)