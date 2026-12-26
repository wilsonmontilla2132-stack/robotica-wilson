# Clase 1: Introducción a la shell (Missing Semester 2026)

## 1. Qué es la shell y qué es Bash
- La **terminal** es la ventana; la **shell** es el programa que corre adentro. Es la interfaz de texto del computador: uno le da inputs (comandos) y ella imprime outputs.
- Hay varios tipos de shell. **Bash** es la que usa Ubuntu por defecto: lee lo que escribimos y también es un pequeño lenguaje de programación.

## 2. Por qué es útil la shell
- Combina programas.
- Es más rápida que las interfaces visuales.
- Tiene muchos recursos abiertos a la comunidad.
- Ayuda a aprender cómo funcionan las cosas realmente.
- Es más fácil integrarla con proyectos.

## 3. Argumentos
- La shell parte lo que escribimos por los espacios. La primera palabra es el **programa** y las demás son **argumentos**.
- Ejemplo: en `head -n 3 notas.txt`, el programa es `head` y los argumentos son `-n`, `3` y `notas.txt`.
- Los que empiezan con guion (flags) cambian el comportamiento del programa.

## 4. echo y comillas
- `echo` imprime lo que le ponemos.
- Sin comillas, la shell separa las palabras y echo las imprime con un solo espacio entre ellas.
- Con comillas dobles, respeta los espacios y lo toma como un solo argumento.
- `\` (barra invertida) le quita lo especial al carácter que viene después, como `$` o las comillas. Sirve en toda la shell, no solo en echo.
- `/` (slash) separa carpetas en una ruta, como `/home/wilson`.

## 5. man y --help
- `man comando` muestra el manual completo. Ejemplo: `man date`.
- `comando --help` (o a veces `-h`) muestra la versión corta.

## 6. Moverse entre carpetas
- `cd carpeta` entra a una carpeta.
- `pwd` dice dónde estoy.
- `.` es la carpeta actual y `..` es la de arriba: `cd ..` sube un nivel.
- Tab autocompleta: escribo las primeras letras, le doy Tab y me muestra las opciones.

## 7. PATH y which
- **PATH** es la lista ordenada de carpetas donde Bash busca el programa que invoco. Usa el primero que encuentra.
- `which comando` dice dónde está el archivo del programa (por ejemplo `/usr/bin/echo`).
- `which -a comando` lista todos los lugares del PATH donde está.

## 8. Ver y procesar archivos
- `ls`: lista el contenido de una carpeta. Sin argumentos, lista la carpeta donde estoy.
- `cat`: imprime el contenido de un archivo.
- `sort`: ordena las líneas alfabéticamente, carácter por carácter. Por eso queda 1, 12, 2, 3: solo mira el primer carácter. Para ordenar números se usa `sort -n`.
- `sort -u`: ordena y quita duplicados.
- `uniq`: quita las líneas repetidas que estén seguidas (por eso se usa después de sort).
- `head -n 1`: la primera línea. `head -n 3`: las primeras 3.
- `tail -n 3`: las 3 últimas.
- `grep`: busca dentro de archivos las líneas que coinciden con un patrón.
- `sed`: edita texto, por ejemplo buscar y reemplazar.
- `find`: busca archivos con las condiciones que le pongamos.
- `awk`: saca datos ordenados en columnas.
- `ssh`: corre comandos en una máquina remota.

## 9. Globs (comodines)
- `*` es cualquier cosa: `ls *.txt` lista todos los archivos que terminan en .txt.
- `?` es exactamente un carácter: `foto?.png` encuentra foto1.png o fotoA.png, pero no foto10.png.
- `{a,b,c}` escribe cada opción de la lista: `ls {a,b,c}.txt` se vuelve `ls a.txt b.txt c.txt`. Ojo: escribe los nombres aunque no existan.

## 10. Canales y redirección
- Hay 3 canales: **0 stdin** (entrada, por defecto el teclado), **1 stdout** (salida normal) y **2 stderr** (errores).
- `>` manda la salida a un archivo y borra lo que tenía.
- `>>` hace lo mismo, pero agrega al final sin borrar.
- `<` hace que el programa lea su input desde un archivo.
- `|` conecta el output de un programa con el input del siguiente.

## 11. Condicionales y test
- Bash tiene `if`, `else`, `while` y `for`.
- `test` (o `[ ]`) hace preguntas de sí o no, por ejemplo si un archivo existe o si dos textos son iguales.

## 12. Ejercicios

### Ejercicio 1
> For this course, you need to be using a Unix shell like Bash or ZSH. If you are on Linux or macOS, you don't have to do anything special. If you are on Windows, you need to make sure you are not running cmd.exe or PowerShell; you can use Windows Subsystem for Linux or a Linux virtual machine to use Unix-style command-line tools. To make sure you're running an appropriate shell, you can try the command `echo $SHELL`. If it says something like `/bin/bash` or `/usr/bin/zsh`, that means you're running the right program.

**Mi respuesta:** `echo $SHELL` muestra qué shell estoy usando: `/bin/bash`. Uso Ubuntu con WSL.

### Ejercicio 2
> What does the `-l` flag to `ls` do? Run `ls -l /` and examine the output. What do the first 10 characters of each line mean? (Hint: `man ls`)

**Mi respuesta:** `ls -l` muestra una lista larga, con más información de cada archivo. Ejemplo:

    drwxr-xr-x  2 root root  4096 Apr 18 2022 boot

- `d`: el tipo. `d` es carpeta, `-` es archivo normal y `l` es enlace (acceso directo).
- `rwx`: el dueño puede leer (r), modificar (w) y entrar (x).
- `r-x`: el grupo puede leer y entrar, pero no modificar.
- `r-x`: los demás pueden leer y entrar, pero no modificar.
- `2`: número de enlaces. `root root`: dueño y grupo.
- `4096`: tamaño de la ficha de la carpeta (no de su contenido).
- `Apr 18 2022`: fecha de última modificación.
- `boot`: el nombre. La carpeta está en `/`.

### Ejercicio 3
> In the command `find ~/Downloads -type f -name "*.zip" -mtime +30`, the `*.zip` is a "glob". What is a glob? Create a test directory with some files and experiment with patterns like `ls *.txt`, `ls file?.txt`, and `ls {a,b,c}.txt`.

**Mi respuesta:**
- `ls *.txt`: todos los archivos que terminan en .txt.
- `ls file?.txt`: los que tienen un carácter después de file (file1, fileW, fileZ).
- `ls file??.txt`: los que tienen dos caracteres (file10, fileXX).
- `ls {a,b,c}.txt`: a.txt, b.txt y c.txt. Si uno no existe, ls se queja.

El comando `find` busca en Descargas archivos normales (`-type f`) que terminen en .zip y que se hayan modificado hace más de 30 días (`-mtime +30`). `"*.zip"` va entre comillas para que el patrón lo use `find` y no Bash.

### Ejercicio 4
> What's the difference between `'single quotes'`, `"double quotes"`, and `$'ANSI quotes'`? Write a command that echoes a string containing a literal `$`, a `!`, and a newline character.

**Mi respuesta:**
- Comillas simples `'...'`: imprimen todo literal.
- Comillas dobles `"..."`: dejan actuar al `$`. `$HOME` pone el valor de la variable, `$(date)` pone lo que imprime el comando y `$((2+3))` pone el resultado de la cuenta.
- Comillas ANSI `$'...'`: literales, pero `\n` hace un salto de línea.
- Mi comando: `echo $'$\n!'` imprime un `$`, un salto de línea y un `!`.

### Ejercicio 5
> The shell has three standard streams: stdin (0), stdout (1), and stderr (2). Run `ls /nonexistent /tmp` and redirect stdout to one file and stderr to another. How would you redirect both to the same file?

**Mi respuesta:**
- `ls /nonexistent /tmp > lista.txt 2> errores.txt`: la lista de /tmp (canal 1) va a lista.txt y el error de la carpeta que no existe (canal 2) va a errores.txt.
- `ls /nonexistent /tmp > todo.txt 2>&1`: las dos salidas van al mismo archivo. `2>&1` significa "manda el canal 2 a donde va el 1". El orden importa: primero se manda el 1 al archivo.

### Ejercicio 6
> `$?` holds the exit status of the last command (0 = success). `&&` runs the next command only if the previous succeeded; `||` runs it only if the previous failed. Write a one-liner that creates `/tmp/mydir` only if it doesn't already exist.

**Mi respuesta:**
- `$?` guarda la nota del último comando: 0 si salió bien, otro número si falló.
- `&&` corre el siguiente comando solo si el anterior salió bien.
- `||` corre el siguiente comando solo si el anterior falló.
- Mi comando: `test -d /tmp/mydir || mkdir /tmp/mydir`. `test -d` pregunta si la carpeta existe; si no existe, falla, y entonces `||` deja correr `mkdir`, que la crea.

### Ejercicio 7
> Why does `cd` have to be built into the shell itself rather than a standalone program? (Hint: think about what a child process can and cannot affect in its parent.)

**Mi respuesta:** `cd` está dentro de Bash (es un builtin) porque cada programa aparte corre como proceso hijo, y un hijo no puede cambiar la carpeta de su padre. Si `cd` fuera un programa aparte, se movería el hijo y yo me quedaría donde estaba. `cd` es para moverme yo.

### Ejercicio 8
> Write a script that takes a filename as an argument (`$1`) and checks whether the file exists using `test -f` or `[ -f ... ]`. It should print different messages depending on whether the file exists.

**Mi respuesta:** script `revisar.sh`:

    if [ -f "$1" ]; then
        echo "el archivo existe"
    else
        echo "el archivo no existe"
    fi

- `$1` es el nombre que le doy al correrlo.
- `[ -f "$1" ]` pregunta si ese archivo existe.
- Se corre con `bash revisar.sh lista.txt`: si existe imprime "el archivo existe", y si no, "el archivo no existe".

## 13. Lo que más me costó
entender como funcionan los programas, pro dentro y la estructura al construir comandos para shell


---
Enunciados de los ejercicios tomados de [The Missing Semester of Your CS Education](https://missing.csail.mit.edu/2026/course-shell) (MIT), licencia CC BY-NC-SA 4.0. Apuntes y respuestas: Wilson Montilla.
