**FUNCIONES DE LA CLASE "HighScoreLibrary":**

**HighScore(bool _defaultList, int _sizeList): Constructor del Objeto HighScore.**

El primer parámetro es un booleano que si es true crea una lista con objetos de tipo "NodeScore" , estos NodeScore contienen a su vez dos valores: el score y el name que representan el puntaje y el nombre del jugador, cada "NodeScore" representa a un jugador en la lista del HighScore. Esta lista se podrá modificar en el trascurso del programa una vez haya sido creada.
y al ser creada se crea una lista con tamaño pre definido de 15 elementos (el segundo parámetro no tiene importancia si se crea la lista por defecto, osease si el boleano _defaultList es true).

El segundo parámetro es un entero que representa el tamaño de la lista de tipo "NodeScore" a crear. Para que este valor sea tomado en cuenta y crear una lista de tamaño y elementos personalizados desde el principio el parametro _defaultList debe ser false.

**int InsertScore(int score, string name); **

Esta funcion siempre retornara 0.

Esta función recibe el puntaje del jugador y su nombre insertara estos datos en un NodeScore para luego agregarlo a la lista de HighScore. Al llamar a esta funcion el NodeScore creado dentro de esta se insertara basandose en el parametro score ingresado, insertando asi el NodeScore y dejando la tabla de puntajes ordenada desde el puntaje mas grande hasta el puntaje mas chico.

Cuando la lista este en su tamaño maximo y se llame a esta función, Esta eliminara el NodeScore con puntaje mas chico, Ya sea el recién ingresado o un NodeScore que ya estaba en la lista.

** int GetSizeListHighScore(); **

Retorna el tamaño maximo que puede tener la lista (No retorna el tamaño actual de la lista).

**int GetSizeInternalListHighScore();**

Retorna el tamaño actual de la lista de HighScore.

**NodeScore GetNodeScore(int indexScore)**

Retorna el nodo sub i indicado por parametro.
Ejemplo crea una lista con 3 NodeScore si ingresa como parametro el 0 le retornara el primer nodo
de la lista.

ADVERTENCIA: Llamar a esta funcion y ingresar un subindice que no coincida con ningun sub indice de la lista ocasionara un fatal error. ya que esta función retorna un puntero al NodeScore.

** void ClearListHighScore()**

Elimina todos los elementos de la lista del HighScore.

** ~HighScore() **

Destructor de la clase recuerde que esta libreria se maneja con objetos asique no se olvide de llamar a su delete correspondiente ;) 


sino gentile te va a bajar 2 puntos al parcial.

