# Retratos del Valle
Samples y patch de Pure Data para la interpretación del tercer movimiento "Puesta del Sol" del quinteto de alientos "Retratos del Valle" de Oscar Márquez.

![Patch de Pure Dad Puesta del Sol, Oscar Márquez](/Pure_data.png)
![Consola de Pure Data](/Consola.png)

## Instrucciones Previas.
1. Descargar e Instalar Pure Data Vanilla
   Url: https://puredata.info/downloads
2. Descargar la carpeta "Pajoros" completa, asegurándose de que la totalidad de los archivos estén en una misma carpeta
---
**ADVERTENCIA: MANTENER UN VOLUMEN MUY BAJO EN EL DISPOSITIVO (2 A 10)**

## Preparación
1. Abrir el archivo *"Sale_el_Sol.pd"*
  Se abrirán dos ventanas de Pure Data.
a. La Consola identificada con el nombre [*"Pd (Versión Instalada, ej. 0.55.2)"*](/Pure_data.png)
   b. El Patch identificado con el nombre del Patch [*"Sale_el_Sol.pd"*](/Consola.png)
2. Asignar la salida de Audio
   a. Medios
   b. Configuraciones de Audio
   c. Dispositivos de Salida (Elegir el dispositivo de Salida) Canales: 2
   d. Aplicar y Aceptar
3. En la consola, prender el audio haciendo click en el recuadro a un lado de "DSP"
  "Audio Encendio" indica que los samples podrán escucharse
4. En el Paatch, entrar en modo intérprete (CRTL + E) El cursor deberá verse como un cursor normal y NO como una una mano con el índice levantado 
5. Accionar los botones para hacer sonar los samples
    a. Cuadrados blancos con un circulo en su interior, hacer click preferentemente dentro del círculo
    b. Una coloratura oscura indicará su correcto funcionamiento
    c. Aumentar el volumen poco a poco hasta que el sonido de los samples se escuche en la totalidad de la sala.

## Opcionales
6. Configuración MIDI (en caso de ser necesario)
   a. Conectar el dispositivo MIDI
   b. Medios
   c. Configuración MIDI
   d. Dispositivos de Entrada (Elegir el nombre del controlador)
   e. Aplicar y Aceptar
   Los samples están asignados SOLO a las teclas blancas en la octava de C4 a C5 
   NOTA: (C4, D4, E4, F4, G4, A4, B4, C5)
   MIDI: (60, 62, 64, 65, 67, 69, 71, 72)
    6. Para asignar otros botones o teclas:
        a. Cambiar el valor dentro de los recuadros **[sel #]** por el valor midi de la tecla nueva o botón
        Ej. **[sel 50]**
7. En caso de que sea proyectada la pantalla y el público pueda ver el Patch de Pure Data
    a. Hacer Click dentro del mensaje **colors #141519(...)**
    b. El color de fondo cambiará a un azulado, así como el color de los objetos para una vista un c. poco más estética.
    d. En caso de que NO cambie, cerrar Pure Data por completo (Patch y Consola), volver a abrir (desde la aplicación, no desde el     patch) e intentar de nuevo.
---
## Interpretación
1. Al llegar el tercer movimiento, después de la parte inicial del corno, los músicos (Flauta, Oboe, Claarinete y Fagot) deberán esperar a que el archivo de audio (Sample) correspondiente a su módulo se reproduzca.
2. Una vez escuchado el Sample, tocar el módulo correspondiente
3. Se tocarán en el órden indicado en la partitura, dejando tiempo a que se escuche el archivo de audio, se toque el módulo para la reproducción del siguiente Sample
4. Una vez tocados todos los módulos en órden, se tocarán módulos de manera aleatoria dejando un tiempo entre un módulo y otro, apresurando y aumentando la dinámica poco a poco la interpretación hasta que todos estén tocando al mismo tiempo con dinámica fuerte
5. Después de la entrada del corno, morendo poco a poco hasta el niente. 
