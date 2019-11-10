La diferencia básica entre next() y nextLine() es la siguiente:

* **next()** lee hasta que encuentra un espacio (para de leer en el primer espacio)

* **nextLine()** lee toda la línea (para de leer en el salto de línea)

Imaginemos que pedimos al usuario que introduzca un saludo por la línea de comandos:

System.out.println("Introduce un saludo");

Asignamos a este String Hola lo que introduce el usuario mediante un next():

String s1 = scanner.next()

Si el usuario introduce “Buenos días” el String s1 tendrá como valor únicamente “Buenos” ya que deja de leer cuando encuentra un espacio.

Para solucionar esto hemos de utilizar nextLine(), que leerá todo lo que introduzca el usuario hasta el salto de línea.