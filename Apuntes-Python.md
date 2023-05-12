<p>Python es un lenguaje de programación interpretado, dinámico y de alto nivel. Fue creado por Guido van Rossum a principios de los 90 y su última versión estable es Python 3.</p>

# Imprimir texto en la consola

<p>Para imprimir texto en la consola se utiliza la función <code>print()</code>. Por ejemplo:</p>

<pre><code class="language-python">
print("Hola mundo!")
</code></pre>

# Asignar valores a variables

<p>Para asignar un valor a una variable se utiliza el operador <code>=</code>. Por ejemplo:</p>

<pre><code class="language-python">
x = 10
</code></pre>

# Tipos de datos

<p>Python tiene varios tipos de datos incorporados, como enteros (<code>int</code>), flotantes (<code>float</code>), cadenas de texto (<code>str</code>) y booleanos (<code>bool</code>), entre otros. Por ejemplo:</p>

<pre><code class="language-python">
numero = 42
precio = 3.99
nombre = "Juan"
es_valid = True
</code></pre>
<p> Para mostrar que tipo de datos de las variables: </p>

<pre><code class="language-python">
print(type(numero))  # &lt;class 'int'>
print(type(precio))  # &lt;class 'float'>
print(type(nombre))  # &lt;class 'str'>
print(type(es_valido))  # &lt;class 'bool'>
</code></pre>

# Uso de f-strings

<p>Las f-strings son una forma sencilla y legible de incluir variables dentro de cadenas de texto. Para utilizarlas, se colocan las variables dentro de llaves <code>{}</code> dentro de una cadena de texto precedida por la letra f. Por ejemplo:</p>

<pre><code class="language-python">
nombre = "Juan"
edad = 30
saludo = f"Hola, mi nombre es {nombre} y tengo {edad} años"
print(saludo)
</code></pre>

<p>Esto imprimirá:</p>

<pre><code>
Hola, mi nombre es Juan y tengo 30 años
</code></pre>

# Operadores matemáticos
<p>Python incluye varios operadores matemáticos incorporados, como suma (+), resta (-), multiplicación (*), división (/), división entera (//), módulo (%), raíz cuadrada (**0.5) y potencia (**). También se pueden utilizar paréntesis para agrupar operaciones. Por ejemplo:</p>
<pre><code class="language-python">
a = 10
b = 3

print(a + b)   13
print(a - b)   7
print(a * b)   30
print(a / b)   3.3333333333333335
print(a // b)   3
print(a % b)   1
print(a ** b)   1000
print(a ** 0.5)   3.1622776601683795
</code></pre>

# Redondeo de números
<p>Python proporciona dos funciones incorporadas para el redondeo de números: round() y format(). La función round() se utiliza para redondear un número al entero más cercano, con la opción de especificar el número de dígitos decimales para redondear. Por ejemplo:</p>
<pre><code class="language-python">
x = 3.14159
print(round(x))   3
print(round(x, 2))   3.14
print(round(x, 3))   3.142
</code></pre>
<p>La función format() se utiliza para formatear un número con un número específico de dígitos decimales, y también se puede utilizar para redondear un número. Por ejemplo:</p>
<pre><code class="language-python">
x = 3.14159
print("{:.0f}".format(x))   3
print("{:.2f}".format(x))   3.14
print("{:.3f}".format(x))   3.142
</code></pre>
<p>En ambos casos, el número se redondeará al entero más cercano si el número de dígitos decimales es 0.</p>

# Búsqueda de caracteres o cadenas de caracteres en un string
<p>En Python, es posible buscar la posición de un caracter o cadena de caracteres dentro de un string utilizando el método <code>index()</code>. Este método devuelve el índice de la primera aparición de la cadena de caracteres buscada en el string. Por ejemplo:</p>
<pre><code class="language-python">
texto = "Python es un lenguaje de programación popular."
posicion = texto.index("lenguaje")
print(posicion)   15
</code></pre>
<p>También es posible especificar un índice de inicio y un índice de fin para restringir la búsqueda a una subcadena del string. Las apariciones antes del índice de inicio y después del índice de fin se ignoran. Por ejemplo:</p>
<pre><code class="language-python">
texto = "Python es un lenguaje de programación popular."
posicion = texto.index("lenguaje", 10, 25)
print(posicion)   15
</code></pre>
<p>También es posible buscar la posición de la última aparición de la cadena de caracteres buscada en el string utilizando el método <code>rindex()</code>. Este método funciona de la misma manera que <code>index()</code>, pero busca en sentido inverso desde el final del string. Por ejemplo:</p>
<pre><code class="language-python">
texto = "Python es un lenguaje de programación popular."
posicion = texto.rindex("o")
print(posicion)   44
</code></pre>

# Extracción de subcadenas de un string mediante slicing
<p>En Python, es posible extraer una subcadena de un string utilizando la técnica de slicing o rebanado. El slicing permite seleccionar una porción del string especificando un índice de inicio, un índice de fin y un paso. Por ejemplo:</p>
<pre><code class="language-python">
saludo = "Hola Mundo"
subcadena = saludo[2:6]
print(subcadena)   "la_M"
</code></pre>
<p>En este ejemplo, la subcadena seleccionada comienza en el índice 2 ("l") y finaliza en el índice 6 ("M"), incluyendo ambos índices. El paso es 1 por defecto, lo que significa que se seleccionan los caracteres consecutivos en el rango especificado.</p>
<p>También es posible especificar un paso para seleccionar caracteres no consecutivos. Por ejemplo:</p>
<pre><code class="language-python">
saludo = "Hola Mundo"
subcadena = saludo[::2]
print(subcadena)   "Hl ud"
</code></pre>
<p>En este ejemplo, el paso es 2, lo que significa que se seleccionan los caracteres cada dos posiciones. Esto produce la subcadena "Hl ud". Si se quisieran seleccionar los caracteres cada tres posiciones, el paso sería 3:</p>
<pre><code class="language-python">
saludo = "Hola Mundo"
subcadena = saludo[::3]
print(subcadena)   "Hau"
</code></pre>
<p>Es importante tener en cuenta que los índices de inicio y fin pueden ser negativos, lo que significa que se cuentan desde el final del string. Por ejemplo, el último caracter de un string tiene un índice de -1:</p>
<pre><code class="language-python">
saludo = "Hola Mundo"
ultimo_caracter = saludo[-1]
print(ultimo_caracter)  "o"
</code></pre>
<p>Con los índices negativos también se pueden seleccionar subcadenas desde el final del string. Por ejemplo, para seleccionar los últimos cuatro caracteres de un string:</p>
<pre><code class="language-python">
saludo = "Hola Mundo"
subcadena = saludo[-4:]
print(subcadena)   "undo"
</code></pre>
<p>En este ejemplo, el índice de inicio es -4 y el índice de fin se omite, lo que significa que se seleccionan todos los caracteres hasta el final del string.</p>
<p>En Python, es posible invertir el orden de un string utilizando el slicing con un paso negativo. Por ejemplo:</p>
<pre><code class="language-python">
saludo = "Hola Mundo"
inverso = saludo[::-1]
print(inverso)   "odnuM aloH"
</code></pre>
<p>En este ejemplo, el slicing comienza desde el principio del string (índice 0) y se seleccionan todos los caracteres hasta el final (índice -1), pero con un paso negativo (-1). Esto produce el string "odnuM aloH", que es el string original invertido.</p>

# Métodos de strings en Python
<p> En Python, las cadenas de texto son un tipo de dato muy importante, y para trabajar con ellas existen una gran variedad de métodos útiles que nos permiten manipularlas y extraer información de ellas. A continuación, se presentan algunos de los métodos más comunes:</p>
<h2>Métodos de análisis</h2>
<h3>count</h3>
<p> Este método nos permite contar el número de veces que aparece una subcadena en una cadena dada:</p>
<pre><code class="language-python">
texto = "¡Hola mundo! Hola amigos."
conteo = texto.count("Hola")
print(conteo) # Salida: 2
</code></pre>
<h3>find e index</h3>
<p> Ambos métodos nos permiten encontrar la posición de la primera aparición de una subcadena en una cadena dada. La diferencia entre ellos es que <code>find</code> devuelve <code>-1</code> si la subcadena no se encuentra, mientras que <code>index</code> genera un error:</p>
<pre><code class="language-python">
texto = "¡Hola mundo! Hola amigos."
posicion1 = texto.find("Hola")
posicion2 = texto.index("mundo")
posicion3 = texto.find("Python")
posicion4 = texto.index("Python") Generaría un error

print(posicion1) # Salida: 0
print(posicion2) # Salida: 5
print(posicion3) # Salida: -1
</code></pre>
<h3>rfind y rindex </h3>
<p> Estos métodos funcionan de la misma forma que <code>find</code> e <code>index</code>, pero buscan la última aparición de la subcadena en lugar de la primera:</p>
<pre><code class="language-python">
texto = "¡Hola mundo! Hola amigos."
posicion1 = texto.rfind("Hola")
posicion2 = texto.rindex("mundo")
posicion3 = texto.rfind("Python")
posicion4 = texto.rindex("Python") Generaría un error

print(posicion1) # Salida: 13
print(posicion2) # Salida: 5
print(posicion3) # Salida: -1
</code></pre>
### startswich y endswith
<p> Estos métodos nos permiten comprobar si una cadena dada comienza o termina con una determinada subcadena:</p>
<pre><code class="language-python">
texto = "¡Hola mundo! Hola amigos."
empieza_con_hola = texto.startswith("Hola")
termina_con_amigos = texto.endswith("amigos")

print(empieza_con_hola) # Salida: False
print(termina_con_amigos) # Salida: True
</code></pre>
### isdigit()
<p>El método <code>isdigit()</code> determina si todos los caracteres de la cadena son dígitos, o pueden transformar números, incluidos aquellos correspondientes a lenguas orientales.</p>
<pre><code class="language-python">
"abc123".isdigit()
>>False
</code></pre>
### isnumeric()
<p>El método <code>isnumeric()</code> determina si todos los caracteres de la cadena son números, incluye tambien caracteres de connotacion numérica que no necesariamente son dígitos.</p>
<pre><code class="language-python">
"abc123".isnumeric()
>>True
</code></pre>
### isdecimal()
<p>El método <code>isdecimal()</code> determina si todos los caracteres de la cadena son decimales; eso e, formados por dígitos del 0 al 9..</p>
<pre><code class="language-python">
"1234".isdecimal()
>>True
</code></pre>
### isalnum()
<p>El método <code>isalnum()</code> determina si todos los caracteres de la cadena son alfanuméricos.</p>
<pre><code class="language-python">
"abc123".isalnum()
>>True
</code></pre>
### isalpha()
<p>El método <code>isalpha()</code> determina si todos los caracteres de la cadena son alfabéticos.</p>
<pre><code class="language-python">
"abc123".isalpha()
>>False
</code></pre>
### islower()
<p>El método <code>islower()</code> determina si todos todos los caracteres de la cadena son minúsculas.</p>
<pre><code class="language-python">
"abcdef".islower()
>>True
</code></pre>
### isupper()
<p>El método <code>isupper()</code> determina si todos todos los caracteres de la cadena son mayúsculas.</p>
<pre><code class="language-python">
"Hola Mundo".isupper()
>>False
</code></pre>
### isprintable()
<p>El método <code>isprintable()</code> devuelve <code>True</code> si todos los caracteres de la cadena son imprimibles o si la cadena está vacía. De lo contrario, devuelve <code>False</code>.</p>
<pre><code class="language-python">
cadena = "Hola Mundo!"
print(cadena.isprintable()) # True

cadena = "Hola\tMundo!"
print(cadena.isprintable()) # False
</code></pre>
<h3>isspace()</h3>
<p>El método <code>isspace()</code> devuelve <code>True</code> si todos los caracteres de la cadena son espacios en blanco, como tabuladores, espacios y saltos de línea. De lo contrario, devuelve <code>False</code>.</p>
<pre><code class="language-python">
cadena = " "
print(cadena.isspace()) # True

cadena = "Hola Mundo!"
print(cadena.isspace()) # False
</code></pre>
## Métodos de transformación
<h3>capitalize()</h3>
<p>El método <code>capitalize()</code> devuelve una copia de la cadena con el primer carácter en mayúscula y el resto en minúscula.</p>
<pre><code class="language-python">
cadena = "hola mundo"
print(cadena.capitalize())  Hola mundo
</code></pre>
<h3>encode()</h3>
<p>El método <code>encode()</code> devuelve una versión codificada de la cadena.</p>
<pre><code class="language-python">
cadena = "Hola mundo"
print(cadena.encode())  b'Hola mundo'
</code></pre>
<h3>replace()</h3>
<p>El método <code>replace()</code> devuelve una copia de la cadena con todas las ocurrencias de una subcadena dada reemplazada por otra.</p>
<pre><code class="language-python">
cadena = "Hola mundo"
print(cadena.replace("mundo", "Python")) # Hola Python
</code></pre>
<h3>lower()</h3>
<p>El método <code>lower()</code> devuelve una copia de la cadena en minúsculas.</p>
<pre><code class="language-python">
cadena = "Hola Mundo"
print(cadena.lower())  hola mundo
</code></pre>
<h3>upper()</h3>
<p>El método <code>upper()</code> devuelve una copia de la cadena en mayúsculas.</p>
<pre><code class="language-python">
cadena = "Hola Mundo"
print(cadena.upper())  HOLA MUNDO
</code></pre>
<h3>swapcase()</h3>
<p>El método <code>swapcase()</code> devuelve una copia de la cadena con las letras en mayúsculas cambiadas a minúsculas y viceversa.</p>
<pre><code class="language-python">
cadena = "Hola Mundo"
print(cadena.swapcase())  hOLA mUNDO
</code></pre>
<h2>Eliminación de caracteres o espacios en blanco</h2>
<p>Los métodos <code>strip()</code>, <code>lstrip()</code> y <code>rstrip()</code> son utilizados para eliminar caracteres de espacios en blanco (o cualquier otro caracter especificado) al principio o al final de una cadena de texto.</p>
<ul>
    <li><code>strip()</code> elimina los espacios en blanco al principio y al final de la cadena.</li>
    <li><code>lstrip()</code> elimina los espacios en blanco al principio de la cadena.</li>
    <li><code>rstrip()</code> elimina los espacios en blanco al final de la cadena.</li>
</ul>
<p>Ejemplo:</p>
<pre><code class="language-python">
texto = "     Hola mundo!     "

<h2>Elimina los espacios en blanco al principio y al final de la cadena.</h2>
texto = texto.strip()

print(texto)  Salida: "Hola mundo!"
</code></pre>
<p>También se puede especificar qué caracteres eliminar utilizando el argumento de los métodos:</p>
<pre><code class="language-python">
texto = "****Hola mundo!****"

<h2> Elimina los asteriscos al principio y al final de la cadena.</h2>
texto = texto.strip("*")

print(texto)  Salida: "Hola mundo!"
</code></pre>
<h3>center(), ljust() y rjust()</h3>
<p>Los métodos <code>center()</code>, <code>ljust()</code> y <code>rjust()</code> se utilizan para justificar una cadena de texto en una longitud determinada. Estos métodos agregan caracteres de relleno (por defecto, espacios en blanco) antes o después de la cadena para ajustarla a la longitud especificada.</p>
<ul>
    <li><code>center()</code> justifica la cadena en el centro.</li>
    <li><code>ljust()</code> justifica la cadena a la izquierda.</li>
    <li><code>rjust()</code> justifica la cadena a la derecha.</li>
</ul>
<p>Ejemplo:</p>
<pre><code class="language-python">
texto = "Hola mundo"

## Ajusta la cadena a una longitud de 20 caracteres centrada.
texto = texto.center(20)

print(texto)  Salida: "     Hola mundo     "
</code></pre>
## División de cadenas de texto en partes
<p>Los métodos <code>split()</code>, <code>splitlines()</code> y <code>partition()</code> se utilizan para dividir una cadena de texto en varias partes.</p>
<ul>
    <li><code>split()</code> divide la cadena en subcadenas utilizando un separador especificado (por defecto, un espacio en blanco) y devuelve una lista con las subcadenas.</li>
    <li><code>splitlines()</code> divide la cadena en subcadenas utilizando el separador de línea (caracteres de salto de línea) y devuelve una lista con las subcadenas.</li>
    <li><code>partition()</code> divide la cadena en tres partes utilizando un separador especificado y devuelve una tupla con las tres partes. La primera parte es todo lo que está antes del separador, la segunda parte es el separador en sí, y la tercera parte es todo lo que está después del separador.</li>
</ul>
<h3><code>center()</code></h3>
<p>El método <code>center()</code> devuelve una cadena centrada en una cadena de ancho determinado con relleno.</p>
<p>Su sintaxis es la siguiente:</p>
<pre><code class="language-python">
cadena.center(ancho, relleno)
</code></pre>
<ul>
<li><code>ancho</code>: es la longitud total de la cadena resultante.</li>
<li><code>relleno</code>: es el carácter que se utilizará para rellenar la cadena. De forma predeterminada, se utiliza el espacio en blanco.</li>
</ul>
Ejemplo:

<pre><code class="language-python">
cadena = "Hola"
cadena_cent = cadena.center(10, "-")
print(cadena_cent)
# Salida: ---Hola---
</code></pre>
<h3><code>ljust()</code></h3>
<p>El método <code>ljust()</code> devuelve una cadena justificada a la izquierda en una cadena de ancho determinado con relleno.</p>
<p>Su sintaxis es la siguiente:</p>
<pre><code class="language-python">
cadena.ljust(ancho, relleno)
</code></pre>
<ul>
<li><code>ancho</code>: es la longitud total de la cadena resultante.</li>
<li><code>relleno</code>: es el carácter que se utilizará para rellenar la cadena. De forma predeterminada, se utiliza el espacio en blanco.</li>
</ul>
Ejemplo:

<pre><code class="language-python">
cadena = "Hola"
cadena_ljust = cadena.ljust(10, "-")
print(cadena_ljust)
# Salida: Hola------
</code></pre>
<h3><code>rjust()</code></h3>
<p>El método <code>rjust()</code> devuelve una cadena justificada a la derecha en una cadena de ancho determinado con relleno.</p>
<p>Su sintaxis es la siguiente:</p>
<pre><code class="language-python">
cadena.rjust(ancho, relleno)
</code></pre>
<ul>
<li><code>ancho</code>: es la longitud total de la cadena resultante.</li>
<li><code>relleno</code>: es el carácter que se utilizará para rellenar la cadena. De forma predeterminada, se utiliza el espacio en blanco.</li>
</ul>
Ejemplo:

<pre><code class="language-python">
cadena = "Hola"
cadena_rjust = cadena.rjust(10, "-")
print(cadena_rjust)
# Salida: ------Hola
</code></pre>
<h3><code>split()</code>, <code>splitlines()</code> y <code>partition()</code></h3>
<p>Los métodos <code>split()</code>, <code>splitlines()</code> y <code>partition()</code> se utilizan para dividir una cadena en subcadenas.</p>
<h4><code>split()</code></h4>
<p>El método <code>split()</code> permite dividir una cadena de texto en una lista de subcadenas utilizando un separador específico. Por defecto, el separador utilizado es el espacio en blanco. Por ejemplo:</p>
<pre><code class="language-python">
texto = "Hola,este,es,un,ejemplo"
lista = texto.split(",")
print(lista)  # ['Hola', 'este', 'es', 'un', 'ejemplo']
</code></pre>
<p>El método <code>splitlines()</code> divide una cadena de texto en una lista de subcadenas separadas por saltos de línea.</p>
<h3>Dividir una cadena de texto en tres partes</h3>
<p>El método <code>partition()</code> divide una cadena de texto en tres partes, utilizando un separador específico. Devuelve una tupla con las tres partes, donde la segunda parte es el separador. Por ejemplo:</p>
<pre><code class="language-python">
texto = "Hola, este es un ejemplo"
partes = texto.partition(",")
print(partes)  # ('Hola', ',', ' este es un ejemplo')
</code></pre>
<p>El método <code>rpartition()</code> es similar a <code>partition()</code>, pero devuelve una tupla donde la última aparición del separador es el punto de división. Por ejemplo:</p>
<pre><code class="language-python">
texto = "Hola, este es un ejemplo"
partes = texto.rpartition(",")
print(partes)  # ('Hola, este es un ejemplo', ',', '')
</code></pre>
<h3>Unir una lista de subcadenas en una cadena de texto</h3>
<p>El método <code>join()</code> permite unir una lista de subcadenas en una cadena de texto utilizando un separador específico. Por ejemplo:</p>
<pre><code class="language-python">
lista = ['Hola', 'este', 'es', 'un', 'ejemplo']
texto = ",".join(lista)
print(texto)  # 'Hola,este,es,un,ejemplo'
</code></pre>


<h3>Condicionales</h3>

<p>Los condicionales en Python se escriben con la palabra clave <code>if</code>, seguida de una condición y un bloque de código indentado. Por ejemplo:</p>

<pre><code class="language-python">
if x &gt; 0:
    print("x es positivo")
else:
    print("x es negativo o cero")
</code></pre>

<h3>Bucles</h3>

<p>Los bucles en Python se escriben con las palabras clave <code>for</code> o <code>while</code>, seguidas de una variable de iteración y un bloque de código indentado. Por ejemplo:</p>

<pre><code class="language-python">
for i in range(5):
    print(i)

while x &lt; 10:
    x += 1
</code></pre>

<h3>Funciones</h3>

<p>Las funciones en Python se definen con la palabra clave <code>def</code>, seguida del nombre de la función, sus argumentos entre paréntesis y un bloque de código indentado. Por ejemplo:</p>

<pre><code class="language-python">
def suma(a, b):
    return a + b
</code></pre>