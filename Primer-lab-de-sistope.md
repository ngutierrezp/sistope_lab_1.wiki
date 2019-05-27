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