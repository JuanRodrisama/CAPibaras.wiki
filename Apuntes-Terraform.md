<h2>COMANDOS DE INICIALIZACION DEL DIRECTORIO DE TRABAJO</h2>
<ul>
<li><code>terraform -help </code>: Despliega las opciones de Terraform.</li>
<li><code>terraform init </code>: Descarga el directorio, descarga los proveedores</li>
<li><code>terraform init -get-plugins = false </code>: Inicializa el directorio, no descarga los proveedores.</li>
<li><code>terraform init -verify-plugins = false </code>: Inicializa el directorio, no verifica los plugins validando con una firma Hashicorp.</li>
</ul>

<h2>COMANDOS GET</h2>
<ul>
<li><code>terraform get</code>: Descarga y actualiza los módulos mencionados en el módulo raíz.</li>
<li><code>terraform get -update=true</code>: Comprueba las actualizaciones de los módulos ya descargados y los actualiza.</li>
</ul>

<h2>COMANDOS DE APROVISIONAMIENTO DE INFRAESTRUCTURA</h2>
<ul>
<li><code>terraform plan</code>: Crea un plan de ejecución (Dry run).</li>
<li><code>terraform plan -destroy</code>: Muestra un plan de destrucción.</li>
<li><code>terraform apply</code>: Ejecuta los cambios en el entorno real.</li>
<li><code>terraform apply -target</code>: Aplica/despliega los cambios solo en el recurso objetivo.</li>
<li><code>terraform destroy -target</code>: Destruye solo el recurso objetivo y sus dependencias.</li>
<li><code>terraform refresh</code>: Reconcilia el estado del archivo de estado de Terraform con los recursos del mundo real.</li>
<li><code>terraform providers</code>: Obtiene información de los proveedores usando la configuración actual.</li>
</ul>

<h2>COMANDOS DE WORKSPACES</h2>
<ul>
<li><code>terraform workspace new</code>: Crea un nuevo espacio de trabajo y lo selecciona.</li>
<li><code>terraform workspace select</code>: Selecciona un espacio de trabajo existente.</li>
<li><code>terraform workspace list</code>: Lista los espacios de trabajo existentes.</li>
<li><code>terraform workspace show</code>: Muestra el nombre del espacio de trabajo actual.</li>
<li><code>terraform workspace delete</code>: Elimina un espacio de trabajo vacío.</li>
</ul>

<h2>COMANDOS DE FORMATO Y VALIDACIÓN</h2>
<ul>
<li><code>terraform fmt</code>: Formatea el código según la norma canónica HCL.</li>
<li><code>terraform validate</code>: Valida la sintaxis de los archivos de configuración.</li>
</ul>

<h2>COMANDOS DE INSPECCIÓN DE INFRAESTRUCTURA</h2>
<ul>
<li><code>terraform graph</code>: Crea un gráfico de recursos que enumera todos los recursos de la configuración y sus dependencias.</li>
<li><code>terraform output</code>: Enumera todas las salidas del módulo raíz.</li>
<li><code>terraform output instance_public_ip</code>: Lista solo la salida específica.</li>
<li><code>terraform output -json</code>: Lista todas las salidas en formato JSON.</li>
<li><code>terraform show</code>: Proporciona una salida legible para las personas a partir de un archivo de estado o de plan.</li>
</ul>

<h2>COMANDOS DE IMPORTACIÓN</h2>
<ul>
<li><code>terraform import aws_instance.foo i-abcd1234</code>: Importa una instancia de AWS con ID i-abcd1234 en el recurso aws_instance llamado "foo".</li>
</ul>

<h2>COMANDOS DE MANIPULACIÓN DE ESTADO</h2>
<ul>
<li><code>terraform state list</code>: Lista todos los recursos en el archivo de estado.</li>
<li><code>terraform state list aws_instance.my_ec2</code>: Solo lista el recurso con el nombre dado.</li>
<li><code>terraform state mv</code>: Mueve un elemento en el archivo de estado.</li>
<li><code>terraform state rm</code>: Elimina elementos del archivo de estado.</li>
<li><code>terraform state pull</code>: Extrae el estado actual y lo envía a stdout.</li>
<li><code>terraform state push</code>: Actualiza el estado remoto desde un archivo de estado local.</li>
<li><code>terraform state show aws-instance.my_ec2</code>: Muestra los atributos de un solo recurso.</li>
</ul>

<h2>COMANDOS MISCELANEOS</h2>
<ul>
<li><code>echo "1+5"| terraform console</code>: Muestra el resultado esperado de una expresión como salida.</li>
<li><code>terraform taint aws_instance.my_ec2</code>: Marca un recurso gestionado por Terraform como contaminado, lo que obliga a destruirlo y volver a crearlo en la siguiente aplicación.</li>
<li><code>terraform untaint aws_instance.my_ec2</code>: Desmarca un recurso gestionado por Terraform como contaminado.</li>
<li><code>terraform force-unlock LOCK_ID</code>: Elimina el bloqueo del estado de la configuración actual.</li>
<li><code>terraform login</code>: Obtiene y guarda un token de API para Terraform Cloud.</li>
<li><code>terraform logout</code>: Elimina las credenciales almacenadas por Terraform login.</li>
</ul>