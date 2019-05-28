# Lab Sistope 1

### I. Objetivos Generales
Este laboratorio tiene como objetivo aplicar los conceptos de creación de procesos, comunicación entre
estos a través de pipes y envıo de señales con el uso de funciones de tipo exec. La aplicación debe ser escrita
en el lenguaje de programación C sobre sistema operativo Linux.

### II. Objetivos Específicos
1. Conocer y usar las funcionalidades de getopt() como método de recepción de parámetros de entradas.
2. Construir funciones de lectura y escritura de archivos .csv usando fopen(), fread(), y fwrite().
3. Construir una función que permita la búsqueda de puntos en un radio.
4. Practicar técnicas de documentación de programas.
5. Conocer y practicar uso de makefile para compilación de programas.
6. Crear procesos a través del uso de fork().
7. Ejecutar programas usando alguna de los llamados de la familia exec()
8. Comunicar procesos mediante pipes.
### III. Conceptos
##### III.A. Función fork
Esta función crea un proceso nuevo o “proceso hijo” que es exactamente igual que el “proceso padre”. Si
fork() se ejecuta con éxito devuelve:
Al padre: el PID del proceso hijo creado. Al hijo: el valor 0.
Es decir, la única diferencia entre estos procesos (padre e hijos) es el valor de la variable de identificación
PID.
A continuación un ejemplo del uso de fork():

##### III.B. Funciones exec
La familia de funciones exec() reemplaza la imagen de proceso actual con una nueva imagen de proceso. A continuación se detallan los parámetros y el uso de dichas funciones:

* int execl(const char *path, const char *arg, ...);

  * Se le debe entregar el nombre y ruta del fichero ejecutable.

  * Ejemplo:
    ~~~
    execl(”/bin/ls”, ”/bin/ls”, ”-l”, (const char *)NULL); 
    ~~~
* int execlp(const char *file, const char *arg, ..., (const char *)NULL);
  * Se le debe entregar el nombre del fichero ejecutable (implementa b´usqueda del programa).
  * Ejemplo:
    ~~~
    execlp(”ls”, ”ls”, ”-l”, (const char *)NULL);
    ~~~

* int execle(const char *path, const char *arg,..., char * const envp[]);
  * Se le debe entregar el nombre y ruta del fichero ejecutable, recibe además un arreglo de strings con las variables de entorno
  * Ejemplo:
    ~~~
    char *env[] = {”PATH=/bin”, (const char *)NULL;
    execle(”ls”, ”ls”, ”-l”,(const char *)NULL, char *env[]);
    ~~~

* int execv(const char *path, char *const argv[]);
  * Se le debe entregar el nombre y ruta del fichero ejecutable, recibe además un arreglo de strings con los argumentos del programa
  * Ejemplo:
    ~~~
    char *argv[] = {”/bin/ls”,”-l”, (const char*)NULL};
    execv(”ls”,argv);
    ~~~

* int execvp(const char *file, char *const argv[]);
  * Se le debe entregar el nombre del fichero ejecutable (implementa b´usqueda del programa), recibe además un arreglo de strings con los argumentos del programa
  * Ejemplo:
    ~~~
    char *argv[] = {”ls”,”-l”, (const char*)NULL};
    execvp(”ls”,argv);
    ~~~

* int execvpe(const char *file, char *const argv[], char *const envp[]);
  * Se le debe entregar el nombre del fichero ejecutable (implementa b´usqueda del programa), recibe además un arreglo de strings con los argumentos del programa y un arreglo de strings con las variables de entorno
  * Ejemplo:
    ~~~
    char *env[] = {”PATH=/bin”, (const char *)NULL};
    char *argv[] = {”ls”,”-l”, (const char*)NULL};
    execvpe(”ls”,argv,env);
    ~~~

Tomar en consideración que por convención se utiliza como primer argumento el nombre del archivo ejecutable
y además todos los arreglos de string deben tener un puntero NULL al final, esto le indica al computador
que debe dejar de buscar elementos.
Otra cosa importante es que la definición de estas funciones vienen incluidas en la biblioteca unistd.h, que algunos compiladores la incluyen por defecto, pero en ciertos sistemas operativos deben ser incluidas explícitamente al comienzo del archivo con la sentencia 
`#include <unistd.h>`

##### III.C. Funciones pipe
En sistemas operativos basados en UNIX, las funciones pipe son útiles para comunicar procesos relacionados
(padre-hijo). Cabe destacar que la comunicación establecida es de una sola vía, es decir, un proceso escribe
mientras que el receptor solo puede leer lo recibido. Si un proceso intenta leer antes de que algo sea escrito
en el pipe, este se suspender´a hasta que se escriba en el pipe.