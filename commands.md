# COMANDOS DE TERMINAL

## NAVEGACIÓN (Moviéndote por el sistema)

| Comando      | ¿Qué hace?                                                                     | Ejemplo de uso |
|--------------|--------------------------------------------------------------------------------|----------------|
| pwd          | Print Working Directory. Te dice exactamente en qué carpeta estás ahora mismo. | pwd            |
| ls           | List. Muestra los archivos y carpetas que hay donde estás.                     | ls             |
| ls -l        | Muestra la lista con lujo de detalle (permisos, fechas, tamaño).               | ls -l          |
| ls -a        | Muestra absolutamente todo, ¡incluso los archivos ocultos!                     | ls -a          |
| cd <carpeta> | Change Directory. Entra a la carpeta que le indiques.                          | cd Desktop     |
| cd ..        | El doble punto significa "Atrás". Te sube a la carpeta anterior.               | cd ..          |
| cd .         | El punto único significa "Aquí mismo" (el directorio actual).                  | cd .           |

## ARCHIVOS Y CARPETAS (Creación y Destrucción)

| Comando               | ¿Qué hace?                                                     | Ejemplo de uso                                    |
|-----------------------|----------------------------------------------------------------|---------------------------------------------------|
| mkdir <nombre>        | Make Directory. Crea una carpeta nueva.                        | mkdir mis_proyectos                               |
| touch <nombre>        | Crea un archivo completamente vacío.                           | touch index.html                                  |
| rm <archivo>          | Remove. Borra un archivo para siempre (¡con cuidado!).         | rm basura.txt                                     |
| rm -r <carpeta>       | Borra una carpeta y todo lo que tenga adentro (recursivo).     | rm -r carpeta_vieja                               |
| mv <origen> <destino> | Move. Mueve un archivo de lugar. También sirve para renombrar. | mv foto.jpg mis_fotos/   o mv viejo.txt nuevo.txt |

## LECTURA Y UTILIDADES

| Comando          | ¿Qué hace?                                                           | Ejemplo de uso               |
|------------------|----------------------------------------------------------------------|------------------------------|
| cat <archivo>    | Muestra todo el contenido de un archivo directamente en la terminal. | cat instrucciones.txt        |
| open <archivo>   | Abre un archivo o carpeta usando el programa normal de tu Mac.       | open foto.png                |
| curl -o <nombre> | Descarga algo de internet y lo guarda con el nombre que le des.      | curl -o logo.png https://... |

## HERRAMIENTAS EXTRA

| Comando / Símbolo | ¿Qué hace?                                                                 | Ejemplo de uso                              |
|-------------------|----------------------------------------------------------------------------|---------------------------------------------|
| whoami            | Le pregunta a la computadora: "¿Quién soy?". Te dice tu nombre de usuario. | whoami                                      |
| echo "<texto>"    | Imprime el texto que escribas directamente en la pantalla.                 | echo "Hola mundo"                           |
| > (Redirección)   | Atrapa el resultado de un comando y lo inyecta dentro de un archivo.       | echo "1234" > clave.txt   o whoami > id.txt |

## UTILIDADES

| Comando         | ¿Qué hace?                                                              | Ejemplo de uso        |
|-----------------|-------------------------------------------------------------------------|-----------------------|
| brew install    | El instalador mágico de Mac. Trae programas nuevos a tu computadora.    | brew install git      |
| git clone <url> | Clona (descarga) un proyecto de código desde internet a tu computadora. | git clone https://... |
| node <archivo>  | Enciende el motor de JavaScript y ejecuta un archivo de código.         | node boveda.js        |
| npm install     | Descarga librerías y poderes extra para tu código en Node.              | npm install           |
| code .          | La magia visual: Abre Visual Studio Code en la carpeta donde estás.     | code .                |