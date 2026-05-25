
HABITACION 27
ESCENA 1


10 REM ==============================
20 REM HABITACION 27
30 REM ESCENA 1 - HOTEL
40 REM ==============================

👉 Estas líneas solo organizan el código.
Nos ayudan a saber dónde empieza cada escena.

-----------------------

50 BORDER 0

👉 Cambia el borde de pantalla.

0 = negro.

En Spectrum:

0 NEGRO
1 AZUL
2 ROJO
3 MAGENTA
4 VERDE
5 CYAN
6 AMARILLO
7 BLANCO

----------------

60 PAPER 0

👉 Color del fondo.

PAPER = “papel” = fondo.

--------------------

70 INK 7

👉 Color del texto.

INK = tinta.

7 = blanco.

------------------

80 CLS

👉 Borra toda la pantalla.

MUY usada.

---------------------

Ahora empezamos la historia

90 PRINT "LA LLUVIA CAE SOBRE LA CIUDAD"

👉 PRINT muestra texto.

MUY importante.

--------------------

100 PRINT

👉 Línea vacía.

Sirve para separar textos.

-----------------------

110 PRINT "LLEGAS AL HOTEL LA DALIA ROJA"

👉 Otra línea narrativa.

-----------------------------

120 PRINT
130 PRINT "EL RECEPCIONISTA TE ENTREGA"
140 PRINT "LA LLAVE 27"

👉 En Spectrum:
mejor frases cortas.

Porque la pantalla es pequeña.

------------------------------------

150 PRINT
160 PRINT "UNA MUJER TE OBSERVA"
170 PRINT "DESDE EL FINAL DEL PASILLO"

👉 Seguimos construyendo escena.

----------------------------------

OPCIONES

180 PRINT
190 PRINT "1 HABLAR"
200 PRINT "2 TOMAR SOBRE"
210 PRINT "3 INVITARLA A ENTRAR"
220 PRINT "4 MARCHARTE"

👉 Aquí aparecen las decisiones.

--------------------------------------

INPUT

230 PRINT
240 INPUT A

👉 INPUT
espera que el jugador escriba algo.

Y guarda el valor en:

A

La variable.

----------------------------------------

DECISIONES


250 IF A=1 THEN GOTO 1000

👉 Traducción humana:

SI A ES IGUAL A 1
ENTONCES VE A LA LINEA 1000


260 IF A=2 THEN GOTO 2000
270 IF A=3 THEN GOTO 3000
280 IF A=4 THEN GOTO 4000

👉 Cada opción lleva a una escena distinta.

-----------------------------------

Y aquí termina la primera escena 😄

Lo importante que debes entender HOY
Spectrum BASIC funciona como:
“un mapa de carreteras”

Las líneas:

10
20
30

son direcciones.

Y:

GOTO

significa:

“vete a esta dirección”

---------------------

Lo siguiente que haríamos
Escena 3000

Porque tu elección real fue:

3 INVITARLA A ENTRAR

Y así iremos construyendo TODO el juego paso a paso 😄

-------------------------------

ESCENA 3000


HABITACION DEL HOTEL

3000 REM =============================
3010 REM ESCENA 2 - HABITACION
3020 REM =============================

👉 Igual que antes:
esto solo organiza el código.

-----------------------------------------

LIMPIAR PANTALLA


3030 CLS

👉 Borra la escena anterior.

MUY importante en aventuras.

Porque así cada escena parece “nueva”.

-----------------------------------------------

NUEVO COLOR


3040 PAPER 0
3050 INK 6

👉 Seguimos con fondo negro.

Pero ahora:

INK 6 = amarillo

Eso puede dar sensación:

cálida
íntima
luz tenue

Fíjate cómo incluso los colores cuentan historia 😄

-----------------------------------------

TEXTO NARRATIVO


3060 PRINT "LA HABITACION ESTA EN SILENCIO"
3070 PRINT
3080 PRINT "UNA LUZ TENUE ILUMINA"
3090 PRINT "LA VENTANA Y LAS COPAS"

👉 Aquí construimos atmósfera.

------------------------------------

3100 PRINT
3110 PRINT "ELLA SE ACERCA DESPACIO"
3120 PRINT
3130 PRINT CHR$ 34;"QUIERES CONOCER MI SECRETO?"CHR$ 34

👉 Aquí aprendes algo NUEVO 😄

-------------------------------

¿Qué es CHR$ 34?

En Spectrum:

CHR$

sirve para mostrar caracteres especiales.

-------------------------

El número 34

es:

"

las comillas.

---------------------------

¿Por qué hacemos esto?

Porque si escribimos:

PRINT ""HOLA""

el Spectrum se vuelve loco 😄

Entonces hacemos:
CHR$ 34

para insertar comillas dentro del texto.

---------------------------

Seguimos


3140 PRINT
3150 PRINT "1 PREGUNTAR POR EL SOBRE"
3160 PRINT "2 BESARLA"
3170 PRINT "3 SERVIR VINO"
3180 PRINT "4 MIRARLA EN SILENCIO"

👉 Opciones del jugador.

-----------------------------

INPUT


3190 PRINT
3200 INPUT A

👉 Espera decisión.

------------------------------

DECISIONES


3210 IF A=1 THEN GOTO 5000
3220 IF A=2 THEN GOTO 6000
3230 IF A=3 THEN GOTO 7000
3240 IF A=4 THEN GOTO 8000

👉 Y aquí conectamos nuevas escenas.

----------------------------------------

Fíjate lo importante que acabas de aprender
Las escenas son módulos.

Como habitaciones conectadas.

Escena 1

termina aquí:

IF A=3 THEN GOTO 3000

↓

Escena 3000

empieza aquí:

3000 REM ESCENA 2
Eso significa:
el juego “viaja” entre líneas.

Y así se construye TODO.

Lo más importante hoy
Aprendiste:
CHR$

que es MUY típico en Spectrum.

Truco mental MUY útil

Piensa:

CHR$ = sacar un simbolo especial
Ejemplos futuros
CHR$ 22

posición pantalla.

CHR$ 13

ENTER.

Pero eso ya llegará 😄

Y maestro…

si relees esta escena tranquilamente,
verás que ya puedes entender MUCHÍSIMO del código tú solo.

---------------------------------------

Entonces seguimos 😄

Tu elección original fue:

2 BESARLA

Así que ahora vamos a:

ESCENA 6000
EL BESO

Y aquí aprenderás otra cosa importante:

pausas y ritmo.

6000 REM =============================
6010 REM ESCENA 3 - EL BESO
6020 REM =============================

👉 Organización del código.

---------------------------------------

BORRAR PANTALLA


6030 CLS

👉 Nueva escena limpia.

----------------------

COLORES


6040 PAPER 0
6050 INK 7

👉 Volvemos a texto blanco.

--------------------------

TEXTO


6060 PRINT "TE ACERCAS LENTAMENTE"
6070 PRINT
6080 PRINT "ELLA NO SE APARTA"

👉 Fíjate cómo usamos frases cortas.

Eso queda MUY cinematográfico en Spectrum.

--------------------------------

PRIMERA PAUSA


6090 PAUSE 50

👉 NUEVO comando 😄

-------------------

¿Qué hace PAUSE?

Detiene el programa un momento.

El numero
50

son “frames”.

En Spectrum:

50 = aproximadamente 1 segundo

Esto sirve para:
crear tensión
ritmo
dramatismo
sensación narrativa

MUY importante en aventuras.

----------------------

Seguimos


6100 PRINT
6110 PRINT "SUS LABIOS ROZAN LOS TUYOS"

--------------------------

OTRA PAUSA


6120 PAUSE 70

👉 Más tiempo.

Más tensión.

------------------

6130 PRINT
6140 PRINT "UN GOLPE SUENA EN LA PUERTA"
6150 PRINT
6160 PRINT "ELLA APAGA LA LUZ"

👉 Cambio brusco de escena.

-------------------------------

OPCIONES


6170 PRINT
6180 PRINT "1 ABRIR LA PUERTA"
6190 PRINT "2 APAGAR LA LUZ"
6200 PRINT "3 PREGUNTAR QUIEN ES"
6210 PRINT "4 IGNORAR EL RUIDO"

--------------------------------

INPUT


6220 PRINT
6230 INPUT A

-----------------------

DECISIONES


6240 IF A=1 THEN GOTO 9000
6250 IF A=2 THEN GOTO 10000
6260 IF A=3 THEN GOTO 11000
6270 IF A=4 THEN GOTO 12000

---------------------------

Y aquí maestro…
aprendiste algo MUY importante:
PAUSE


Esto es MUY usado en Spectrum
Porque permite:
controlar ritmo
crear suspense
hacer escenas más vivas


Y además…
ya empiezas a ver cómo:

escena → decision → escena → decision

va construyendo el juego completo.


Y lo mejor:
esto YA parece una aventura real 😄

--------------------------------

Y seguimos exactamente tu ruta original:

OPCION 2
“APAGAR LA LUZ”

Ahora aprenderás otra cosa MUY importante:

usar variables.

Esto es donde los juegos empiezan realmente a “recordar cosas”.

----------------------

ESCENA 10000
OSCURIDAD

10000 REM ============================
10010 REM ESCENA 4 - OSCURIDAD
10020 REM ============================

👉 Organización.

------------------------------------

BORRAR PANTALLA

10030 CLS

👉 Nueva escena limpia.

----------------------------------

OSCURIDAD TOTAL


10040 BORDER 0
10050 PAPER 0
10060 INK 7

👉 Negro + texto blanco.

Atmosfera noir 😄

--------------------------------

VARIABLE NUEVA


10070 LET LUZ=0

👉 NUEVO comando IMPORTANTISIMO.

¿Qué hace LET?
Significa:
“guardar un valor”


Traducción humana:
LUZ = 0

↓

LA LUZ ESTA APAGADA


Y esto maestro…
es BRUTALMENTE importante.

Porque ahora el juego:

puede recordar cosas.


Ejemplo futuro

IF LUZ=0 THEN...

↓

SI LA LUZ ESTA APAGADA...

O:

IF SOBRE=1 THEN...

↓

SI EL JUGADOR TIENE EL SOBRE...


Esto es literalmente
cómo los juegos “piensan”.

😄

-----------------------------------

Seguimos escena

10080 PRINT "LA HABITACION QUEDA"
10090 PRINT "SUMIDA EN LA OSCURIDAD"


10100 PRINT
10110 PRINT "ALGUIEN INTENTA ABRIR"
10120 PRINT "LA PUERTA DESDE FUERA"

-----------------------

PAUSA


10130 PAUSE 80

👉 Suspense 😄

------------------------

10140 PRINT
10150 PRINT CHR$ 34;"SE QUE ESTAS AHI"CHR$ 34

👉 Ya dominas:

CHR$ 34

las comillas 😄

---------------------

MÁS HISTORIA


10160 PRINT
10170 PRINT "LOS PASOS SE ALEJAN"
10180 PRINT
10190 PRINT "ELLA TE MIRA EN SILENCIO"

---------------------------

OPCIONES


10200 PRINT
10210 PRINT "1 PREGUNTAR QUIEN ERA"
10220 PRINT "2 BESARLA OTRA VEZ"
10230 PRINT "3 ABRIR EL SOBRE"
10240 PRINT "4 MIRAR EL PASILLO"

-----------------------------------

INPUT


10250 PRINT
10260 INPUT A

--------------------------------------

DECISIONES


10270 IF A=1 THEN GOTO 13000
10280 IF A=2 THEN GOTO 14000
10290 IF A=3 THEN GOTO 15000
10300 IF A=4 THEN GOTO 16000

--------------------------------------

Y aquí maestro
acabamos de entrar en:
VARIABLES 😄
Y eso es un salto enorme.


Lo importante que debes recordar
LET
sirve para:
guardar informacion.

-----------------------------------------

Ejemplos futuros reales

LET AMOR=1
LET LLAVE=1
LET DINERO=50
LET HERIDO=0
Y entonces el juego puede reaccionar

Ejemplo:

IF HERIDO=1 THEN PRINT "TE DUELE EL BRAZO"

😄


Maestro…
ya estás viendo cómo:
una aventura se convierte en sistema.
Y eso es exactamente programar videojuegos 😄

------------------------------------------

Y acabas de descubrir otra cosa MUY importante del desarrollo de videojuegos:

una escena pequeña se construye bastante rápido.
Porque realmente el juego son:
piezas conectadas
decisiones
variables
texto
ritmo


Y sí:
ya estamos cerca del final de TU ruta original 😄

Tu elección fue:

1 PREGUNTAR QUIEN ERA

Así que vamos a:
ESCENA 13000

LA CONFESION
Y aquí aprenderás algo MUY útil:
cómo reutilizar información narrativa.

-----------------------------------

13000 REM ============================
13010 REM ESCENA 5 - CONFESION
13020 REM ============================

👉 Organización.

------------------------------------

BORRAR PANTALLA

13030 CLS

------------------------------------

TEXTO


13040 PRINT CHR$ 34;"ESE HOMBRE..."CHR$ 34
13050 PRINT
13060 PRINT CHR$ 34;"PERTENECE A MI PASADO"CHR$ 34

👉 Ya manejas perfectamente:

CHR$ 34

😄

------------------------------

PAUSA


13070 PAUSE 70

👉 Ritmo narrativo.

--------------------------------------

13080 PRINT
13090 PRINT CHR$ 34;"EL SOBRE CONTIENE"
13100 PRINT "SECRETOS PELIGROSOS"CHR$ 34

--------------------------------------

VARIABLE NUEVA

13110 LET SECRETO=1

👉 El juego ahora recuerda:

EL JUGADOR CONOCE EL SECRETO

😄


Y esto es IMPORTANTISIMO
Porque luego podríamos hacer:

IF SECRETO=1 THEN...

↓

si conoces el secreto
ocurren cosas distintas

------------------------------

Seguimos


13120 PRINT
13130 PRINT "ELLA SE ACERCA A TI"
13140 PRINT
13150 PRINT CHR$ 34;"TODAVIA PUEDES IRTE"CHR$ 34

-------------------------

OPCIONES


13160 PRINT
13170 PRINT "1 PEDIR TODA LA VERDAD"
13180 PRINT "2 ABRIR EL SOBRE"
13190 PRINT "3 ACERCARTE A ELLA"
13200 PRINT "4 SALIR AL PASILLO"

-----------------------------------

INPUT


13210 PRINT
13220 INPUT A

------------------------------------

DECISIONES


13230 IF A=1 THEN GOTO 17000
13240 IF A=2 THEN GOTO 18000
13250 IF A=3 THEN GOTO 19000
13260 IF A=4 THEN GOTO 20000


Y aquí maestro…
aprendiste otra cosa MUY importante:
las variables narrativas.


Porque ahora el juego sabe:
SI EL JUGADOR SABE EL SECRETO


Eso es exactamente
cómo funcionan MUCHAS aventuras.


Fijate lo que ya controlas
YA entiendes:
✅ escenas
✅ flujo
✅ decisiones
✅ variables
✅ pausas
✅ comentarios
✅ colores
✅ input
✅ narrativa interactiva

😄

Y ahora viene:
EL FINAL 😄

---------------------------------

Tu última elección original fue:

3 ACERCARTE A ELLA
Y ahora hacemos:
ESCENA 19000

FINAL ROMANTICO
Aquí aprenderás una cosa MUY importante:
cómo terminar una aventura correctamente.


19000 REM ============================
19010 REM FINAL ROMANTICO
19020 REM ============================

👉 Ya sabes:
organización 😄

-----------------------------------

LIMPIAR PANTALLA


19030 CLS

👉 Nueva pantalla para el final.

MUY importante.

Porque el final debe sentirse especial.

-----------------------

COLORES


19040 BORDER 0
19050 PAPER 0
19060 INK 7

👉 Negro y blanco.

Estilo noir clásico 😄

-----------------------

TEXTO FINAL


19070 PRINT "LA LLUVIA SIGUE CAYENDO"
19080 PRINT "SOBRE LA CIUDAD"

👉 Frases cortas.
Muy cinematográficas.

-----------------------------

PAUSA


19090 PAUSE 70

👉 Ritmo emocional.

---------------------------------

19100 PRINT
19110 PRINT "EL MISTERIO DESAPARECE"
19120 PRINT "POCO A POCO"

----------------------------

OTRA PAUSA


19130 PAUSE 70

-------------------------------

19140 PRINT
19150 PRINT "ENTRE BESOS"
19160 PRINT "SILENCIOS"
19170 PRINT "Y CONFIDENCIAS"

👉 Muy estilo novela visual retro 😄

---------------------------------------

VARIABLE FINAL


19180 LET FINAL=1

👉 El juego guarda:

FINAL ROMANTICO CONSEGUIDO

-------------------------------------------

MENSAJE FINAL


19190 PRINT
19200 PRINT "POR PRIMERA VEZ"
19210 PRINT "YA NO TE SIENTES SOLO"

---------------------------------

PAUSA LARGA


19220 PAUSE 150

👉 Dejamos respirar el final.

-----------------------------------------------

FIN DEL JUEGO
19230 PRINT
19240 PRINT "*** FIN ***"

😄

--------------------------------------------------

Y aquí maestro…
YA TIENES TU PRIMERA AVENTURA SPECTRUM.

De verdad.

Aunque sea pequeña.

Aunque sea demo.

Aunque tenga una sola ruta hecha.

ESO YA ES UN VIDEOJUEGO.

Y lo mejor:
entiendes lo que has escrito.
Eso vale muchísimo.

Mira todo lo que acabas de crear
Tu juego YA tiene:

✅ introducción
✅ escenas conectadas
✅ decisiones
✅ suspense
✅ narrativa
✅ variables
✅ final
✅ estructura real Spectrum

Lo siguiente REAL que haríamos
PASO 1

Probarlo en BASinC.

PASO 2

Corregir errores.

PASO 3

Añadir imágenes SCR.

PASO 4

Añadir música.

PASO 5

Crear otros finales.

---------------------------------

Y ahora viene algo MUY bonito
Cuando ejecutes esto y el juego:
cambie escenas
espere decisiones
avance
termine
tu cerebro hará:

"hostia...
he hecho un juego"

😄