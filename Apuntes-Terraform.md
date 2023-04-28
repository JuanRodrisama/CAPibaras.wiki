<h2>COMANDOS DE INICIALIZACION DEL DIRECTORIO DE TRABAJO<h2>
<ul>
<li><code>terraform -help </code>: Despliega las opciones de Terraform.</li>
<li><code>terraform init </code>: Descarga el directorio, descarga los proveedores</li>
<li><code>terraform init -get-plugins = false </code>: Inicializa el directorio, no descarga los proveedores.</li>
<li><code>terraform init -verify-plugins = false </code>: Inicializa el directorio, no verifica los plugins validando con una firma Hashicorp.</li>
</ul>
COMANDOS GET
- terraform get  --> Descarga y actualiza los módulos mencioandos en el módulo raíz
- terraform get -update = true  --> Los módulos ya descargados se comprobarán en busca de las actualizaciones y se actualizarán
COMANDOS DE APROVISIONAMIENTO DDE INFRAESTRUCTURA
- terraform plan  --> Crea un plan de ejecución (Dry run)
- terraform plan -destroy  --> Muestra un plan de destrucción
- terraform apply  --> Ejecuta los cambios en el entorno real
- terraform apply -target  --> Aplica/despliega los cambios solo en el recurso objetico
- terraform destroy -target  --> Destruye solo el recurso objetivo y sus dependencias
- terraform refresh  --> Reconcilia el estado del archivo de estado Terraform con los recursos del mundo real
- terraform providers  --> Obtiene información de los proveedores usando la configuración actual
COMANDOS DE WORKSPACES
- terraform workspace new  --> Crea un nuevo espacio de trabajo y lo selecciona
- terraform workspace select  --> Selecciona un espacio de trabajo existente
- terraform workspace list  --> Lista los espacios de trabajo existentes
- terraform workspace show  --> Muestra el nombre del espacio de trabajo actual
- terraform workspace delete  --> Elimina un espacio de trabajo vacio
COMANDOS DE FORMATO Y VALIDACION
- terraform fmt  --> Código de formato según la norma canónica HCL
- terraform validate  --> valida la sintaxis de los archivos de configuración
COMANDOS DE INSPACCION DE INTRAESTRUCTURA
- terraform graph  --> Crea un gráfico de recursos que enumera todos los recursos de la configuración y sus dependencias
- terraform output  --> Enumera todas las salidas del modulo raíz
- terraform output instance_public_ip  --> Lista solo la salida específica
- terraform output -json  --> Lista todas las salidas en formato JSON
- terraform show  --> Proporciona una salida legible para las personas a partir de un archivo de estado o de plan
COMANDOS DE IMPORTACION
- terraform import aws_instance.foo i-abcd1234  --> Importa una instancia de ASW con ID i-abcd1234 en el recurso aws_instance llamado "foo"
COMANDOS DE MANIPULACION DE ESTADO
- terraform state list  --> Lista de todos los recursos en el archivo de estado
- terraform state lista aws_instance.my_ec2  --> Solo lista el recurso con el nombre dado
- terraform state mv  --> Mueve un elemento en el archivo de estado
- terraform state rm  --> Elimna elementos del archivo de estado
- terraform state pull  --> Extrae el estado actual y lo envia a stdout
- terraform state push  --> Actualiza el estado remoto desde un archivo de estado local
- terraform state show aws-instance.my_ec2  --> Muestra los atributos de un solo recurso
COMANDOS MISCELANEOS
- echo "1+5"| terraform console  --> Muestra el resultado esperado de una expresión como salida
- terraform taint aws_instance.my_ec2  --> Marca un recurso gestionado por Terraform como contaminado, lo que obliga a destruirlo y volver a crearlo en la siguiente aplicación
- terraform untaint aws_instance.my_ec2  --> Desmarca un recurso gestionndo por Terraorm como contaminado
- terraform force-unlock LOCK_ID  --> Elimina el bloqueo del estado de la configuración actual
- terraform login  --> Obtiene y guarda un token de API para Terraform Cloud
- terraform logout  --> Elimina las credenciales almacenadas por Terraform login