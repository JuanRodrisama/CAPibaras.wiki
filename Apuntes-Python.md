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

<h3>Conversiones de tipos de datos</h3>
<p>En Python, es posible convertir valores de un tipo de datos a otro utilizando las funciones incorporadas <code>int()</code>, <code>float()</code> y <code>str()</code>. Por ejemplo, para convertir un valor de tipo <code>str</code> a <code>int</code>, se puede utilizar la función <code>int()</code>. Por ejemplo:</p>
<pre><code class="language-python">
numero_str = "123"
numero_int = int(numero_str)
print(numero_int)  # 123
</code></pre>
<p>También se puede utilizar la conversión de tipo en combinación con la entrada del usuario para asegurarse de que el valor introducido por el usuario sea un número entero. Por ejemplo:</p>
<pre><code class="language-python">
entrada_usuario = input("Introduce un número entero: ")
numero_int = int(entrada_usuario)
print(numero_int)
</code></pre>
<p>Es importante tener en cuenta que si el valor introducido por el usuario no se puede convertir a un número entero, se producirá un error de tipo. Para evitar esto, se puede utilizar la función <code>try-except</code> para manejar el error de tipo. Por ejemplo:</p>
<pre><code class="language-python">
entrada_usuario = input("Introduce un número entero: ")
try:
    numero_int = int(entrada_usuario)
    print(numero_int)
except ValueError:
    print("La entrada no es un número entero válido.")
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