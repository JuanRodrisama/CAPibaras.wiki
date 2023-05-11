<h2>Apuntes resumidos de Python</h2>

<p>Python es un lenguaje de programación interpretado, dinámico y de alto nivel. Fue creado por Guido van Rossum a principios de los 90 y su última versión estable es Python 3.</p>

<h3>Imprimir texto en la consola</h3>

<p>Para imprimir texto en la consola se utiliza la función <code>print()</code>. Por ejemplo:</p>

<pre><code class="language-python">
print("Hola mundo!")
</code></pre>

<h3>Asignar valores a variables</h3>

<p>Para asignar un valor a una variable se utiliza el operador <code>=</code>. Por ejemplo:</p>

<pre><code class="language-python">
x = 10
</code></pre>

<h3>Tipos de datos</h3>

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

<h3>Uso de f-strings</h3>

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

<h3>Operadores matemáticos</h3>
<p>Python incluye varios operadores matemáticos incorporados, como suma (+), resta (-), multiplicación (*), división (/), división entera (//), módulo (%), raíz cuadrada (**0.5) y potencia (**). También se pueden utilizar paréntesis para agrupar operaciones. Por ejemplo:</p>
<pre><code class="language-python">
a = 10
b = 3

print(a + b)  # 13
print(a - b)  # 7
print(a * b)  # 30
print(a / b)  # 3.3333333333333335
print(a // b)  # 3
print(a % b)  # 1
print(a ** b)  # 1000
print(a ** 0.5)  # 3.1622776601683795
</code></pre>

<h3>Redondeo de números</h3>
<p>Python proporciona dos funciones incorporadas para el redondeo de números: round() y format(). La función round() se utiliza para redondear un número al entero más cercano, con la opción de especificar el número de dígitos decimales para redondear. Por ejemplo:</p>
<pre><code class="language-python">
x = 3.14159
print(round(x))  # 3
print(round(x, 2))  # 3.14
print(round(x, 3))  # 3.142
</code></pre>
<p>La función format() se utiliza para formatear un número con un número específico de dígitos decimales, y también se puede utilizar para redondear un número. Por ejemplo:</p>
<pre><code class="language-python">
x = 3.14159
print("{:.0f}".format(x))  # 3
print("{:.2f}".format(x))  # 3.14
print("{:.3f}".format(x))  # 3.142
</code></pre>
<p>En ambos casos, el número se redondeará al entero más cercano si el número de dígitos decimales es 0.</p>

<h3>Búsqueda de caracteres o cadenas de caracteres en un string</h3>
<p>En Python, es posible buscar la posición de un caracter o cadena de caracteres dentro de un string utilizando el método <code>index()</code>. Este método devuelve el índice de la primera aparición de la cadena de caracteres buscada en el string. Por ejemplo:</p>
<pre><code class="language-python">
texto = "Python es un lenguaje de programación popular."
posicion = texto.index("lenguaje")
print(posicion)  # 15
</code></pre>
<p>También es posible especificar un índice de inicio y un índice de fin para restringir la búsqueda a una subcadena del string. Las apariciones antes del índice de inicio y después del índice de fin se ignoran. Por ejemplo:</p>
<pre><code class="language-python">
texto = "Python es un lenguaje de programación popular."
posicion = texto.index("lenguaje", 10, 25)
print(posicion)  # 15
</code></pre>
<p>También es posible buscar la posición de la última aparición de la cadena de caracteres buscada en el string utilizando el método <code>rindex()</code>. Este método funciona de la misma manera que <code>index()</code>, pero busca en sentido inverso desde el final del string. Por ejemplo:</p>
<pre><code class="language-python">
texto = "Python es un lenguaje de programación popular."
posicion = texto.rindex("o")
print(posicion)  # 44
</code></pre>

<h3>Extracción de subcadenas de un string mediante slicing</h3>
<p>En Python, es posible extraer una subcadena de un string utilizando la técnica de slicing o rebanado. El slicing permite seleccionar una porción del string especificando un índice de inicio, un índice de fin y un paso. Por ejemplo:</p>
<pre><code class="language-python">
saludo = "Hola Mundo"
subcadena = saludo[2:6]
print(subcadena)  # "la_M"
</code></pre>
<p>En este ejemplo, la subcadena seleccionada comienza en el índice 2 ("l") y finaliza en el índice 6 ("M"), incluyendo ambos índices. El paso es 1 por defecto, lo que significa que se seleccionan los caracteres consecutivos en el rango especificado.</p>
<p>También es posible especificar un paso para seleccionar caracteres no consecutivos. Por ejemplo:</p>
<pre><code class="language-python">
saludo = "Hola Mundo"
subcadena = saludo[::2]
print(subcadena)  # "Hl ud"
</code></pre>
<p>En este ejemplo, el paso es 2, lo que significa que se seleccionan los caracteres cada dos posiciones. Esto produce la subcadena "Hl ud". Si se quisieran seleccionar los caracteres cada tres posiciones, el paso sería 3:</p>
<pre><code class="language-python">
saludo = "Hola Mundo"
subcadena = saludo[::3]
print(subcadena)  # "Hau"
</code></pre>
<p>Es importante tener en cuenta que los índices de inicio y fin pueden ser negativos, lo que significa que se cuentan desde el final del string. Por ejemplo, el último caracter de un string tiene un índice de -1:</p>
<pre><code class="language-python">
saludo = "Hola Mundo"
ultimo_caracter = saludo[-1]
print(ultimo_caracter)  # "o"
</code></pre>
<p>Con los índices negativos también se pueden seleccionar subcadenas desde el final del string. Por ejemplo, para seleccionar los últimos cuatro caracteres de un string:</p>
<pre><code class="language-python">
saludo = "Hola Mundo"
subcadena = saludo[-4:]
print(subcadena)  # "undo"
</code></pre>
<p>En este ejemplo, el índice de inicio es -4 y el índice de fin se omite, lo que significa que se seleccionan todos los caracteres hasta el final del string.</p>
<p>En Python, es posible invertir el orden de un string utilizando el slicing con un paso negativo. Por ejemplo:</p>
<pre><code class="language-python">
saludo = "Hola Mundo"
inverso = saludo[::-1]
print(inverso)  # "odnuM aloH"
</code></pre>
<p>En este ejemplo, el slicing comienza desde el principio del string (índice 0) y se seleccionan todos los caracteres hasta el final (índice -1), pero con un paso negativo (-1). Esto produce el string "odnuM aloH", que es el string original invertido.</p>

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