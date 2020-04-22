**PASOS**

**IMPORTANTE:** PARA QUE TODOS ESTOS PASOS FUNCIONEN LA CARPETA "HighScoreLibrary" DEBE ESTAR DENTRO DE LA CARPETA DEL PROYECTO

<a href="https://ibb.co/1RKLqpF"><img src="https://i.ibb.co/Jr2K7bD/Paso-0.png" alt="Paso-0" border="0"></a>

* Paso 1: Crear un proyecto de C++ en Visual Studio y crear el main del proyecto(IMPORTANTE).

* Paso 2: click derecho en el proyecto->propiedades

<a href="https://ibb.co/hX1d0qG"><img src="https://i.ibb.co/s5J17BT/Paso-1.png" alt="Paso-1" border="0"></a>

* Paso 3: Configuro para que modo lo quiero, yo en este caso hare el ejemplo con debug x86 pero de igual forma estos pasos se pueden aplicar para cualquiera de los modos ya sea debug x64 como release x86 como tambien release x64.

<a href="https://ibb.co/KG6qWg0"><img src="https://i.ibb.co/xshj6bC/Paso-2.png" alt="Paso-2" border="0"></a>

* Paso 4: Voy a C/C++ -> General-> Directorios de inclucion adicionales le doy a la flechita y preciono en editar.
a continuacion se me abrira una nueva ventana que veremos en el paso 5.

<a href="https://ibb.co/c3BSHqc"><img src="https://i.ibb.co/Syj48SX/Paso-3.png" alt="Paso-3" border="0"></a><br /><a target='_blank' href='https://es.imgbb.com/'>

* Paso 5: Preciono el boton de la carpetita con el asterisco y luego preciono el boton de los tres puntos y busco la carpeta include que esta alojada en la carpeta "HighScore" que bajaste en el release de github una vez encontrada damos al boton "Seleccionar Carpeta".

<a href="https://ibb.co/N283txM"><img src="https://i.ibb.co/Xxh4jXq/Paso-4.png" alt="Paso-4" border="0"></a><br /><a target='_blank' href='https://es.imgbb.com/'>

<a href="https://ibb.co/87rVhVs"><img src="https://i.ibb.co/LZxfGfR/Paso-5.png" alt="Paso-5" border="0"></a>

* Paso 6: Luego de que la direccion del archivo se quede copiada en la ventana que habiamos abierto en el paso 4 borraremos toda la direccion hasta llegar al nombre de nuestro proyecto y en su lugar pondremos esto: $(SolutionDir) al lado de este comando debe quedar el resto de la direccion que nos lleva a la carpeta Include.

<a href="https://ibb.co/x2j1XV6"><img src="https://i.ibb.co/10qr7HT/Paso-6.png" alt="Paso-6" border="0"></a><br /><a target='_blank' href='https://es.imgbb.com/'>

* Paso 7: Vamos a ir a Vinculador->General->Directorio de Bibliotecas Adicionales, y haremos el mismo procedimiento que hicimos con la carpeta include, solo que esta vez buscando la carpeta lib_x32 ubicada en en la carpeta: 
HighScore->lib->Debug->lib_x32.
Nos Deberia quedar asi al terminar:

<a href="https://ibb.co/fdxMXtz"><img src="https://i.ibb.co/Wv2nHF4/Paso-7.png" alt="Paso-7" border="0"></a>

* Paso 8: Vamos a ir a Vinculador->Entrada->Dependencias Adicionales-> vamos a la flechita->editar y escribimos CodeHS.Lib en el recuadro blanco como lo muestra la foto.

<a href="https://ibb.co/85hs5sW"><img src="https://i.ibb.co/C7r878k/Paso-8.png" alt="Paso-8" border="0"></a>

* Paso 9 Darle al boton Aplicar y luego al boton Aceptar.

* Paso 10(OPCIONAL) Bajarse el proyecto de ejemplo y ver como se usa la libreria.
