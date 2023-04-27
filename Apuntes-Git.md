<h2>Resumen de comandos generales de Git</h2>
<ul>
	<li><code>git config --global user.name "&lt;nombre&gt;"</code> - Configura el nombre de usuario</li>
	<li><code>git config --global user.email "&lt;email&gt;"</code> - Configura el email del usuario</li>
	<li><code>git config --global --list</code> - Lista de configuración</li>
	<li><code>git config --global -e</code> - Ver nombre y email y usuario</li>
	<li><code>git init</code> - Inicializa el repositorio en la carpeta</li>
	<li><code>git status</code> - Información sobre commits y ramas sobre las que estamos trabajando</li>
<ul>
	<li><code>git status --short</code></li>
</ul>
	<li><code>git add .</code> - Prepara todos los archivos para hacer commit</li>
	<li><code>git reset &lt;archivo&gt;</code> - Elimina el archivo para hacerle commit</li>
	<li><code>git commit -m "&lt;nombre del commit&gt;"</code> - Realiza el commit</li>
	<li><code>git commit -am "&lt;nombre del commit&gt;"</code> - Realiza el commit sin la necesidad de hacer el add</li>
	<li><code>git log</code> - Para ver el log de git</li>
	<li><code>git checkout -- .</code> - Reconstruir en el último commit</li>
	<li><code>git branch</code> - Te dice en qué rama estás trabajando</li>
	<li><code>git branch -m master main</code> - Cambia el nombre de la rama "master" a "main"</li>
	<li><code>git config --global init.defaultBranch main</code> - Inicia por defecto en la rama "main"</li>
	<li><code>git diff</code> - Busca modificaciones desde el último commit (mejor hacerlo con VSCode)</li>
	<li><code>git commit --amend -m "&lt;nota&gt;"</code> - Modificar el último nombre del commit</li>
	<li><code>git reset --soft HEAD^</code> - El HEAD^ apunta al último commit de la rama "main"</li>
	<li><code>git reset --hard &lt;hash del commit&gt;</code> - Para volver al momento del commit que has puesto en el hash</li>
<ul>
    <li><code>soft</code> - No destructivo</li>
    <li><code>Mixed</code> - Mixto</li>
    <li><code>Hard</code> - Destructivo</li>
</ul>
	<li><code>git reflog</code> - Historial de todos los cambios</li>
	<li><code>git mv &lt;nombre viejo archivo&gt; &lt;nombre nuevo archivo&gt;</code> - Renombra un archivo</li>
	<li><code>git rm &lt;nombre archivo&gt;</code> - Elimina un archivo</li>
	<li><code>git branch &lt;nombre&gt;</code> - Crea una rama</li>
	<li><code>git checkout &lt;nombre de la rama&gt;</code> - Para cambiar a esa rama</li>
        <li><code>git tag &lt;name&gt;</code>: Coloca un tag a un commit.</li>
        <li><code>git tag -a &lt;text&gt; -m "&lt;text&gt;"</code>:</code>: Crea un tag con anotación y mensaje.</li>
        <li><code>git show &lt;nombre del tag&gt;</code>: Muestra los datos de un commit con el nombre del tag.</li>
        <li><code>git stash</code>: Baúl donde guardar de forma temporal el proyecto.</li>
        <li><code>git stash list</code>: Lista de los stash.</li>
        <li><code>git stash pop</code>: Carga el stash.</li>
        <li><code>git stash clear</code>: Limpia los registros de stash.</li>
        <li><code>git stash apply stash@{&lt;numero&gt;}</code>: Te devuelve a un stash.</li>
        <li><code>git stash drop stash@{&lt;numero&gt;}</code>: Elimina un stash.</li>
        <li><code>git stash show stash@{&lt;numero&gt;}</code>: Información sobre un stash.</li>
        <li><code>git stash save "&lt;text&gt;"</code>: Se agrega una etiqueta a un stash.</li>
        <li><code>git stash list --stat</code>: Información sobre la listas de stash.</li>
        <li><code>git rebase &lt;master&gt;</code>: Integra modificaciones de una rama a otra.</li>
        <li><code>git rebase –i HEAD~&lt;numero de commits antes del header&gt;</code>: Para unir 2 commits, cambiar nombre de un commit.</li>
        <li><code>git push –u &lt;nombre repositorio&gt; &lt;branch&gt;</code>: Sube los cambios locales al repositorio remoto y establece la rama como upstream para futuros push.</li>
</ul>
<h2>Git Pull, Push, Clone</h2>
<ul>
  <li><code>git remote add origin &lt;url&gt;</code>: Asocia el repositorio local con un repositorio remoto y establece el nombre del repositorio remoto como "origin". La URL es la dirección del repositorio remoto que quieres asociar.</li>
  <li><code>git clone &lt;url&gt;</code>: Clona un repositorio remoto en tu máquina local. La URL es la dirección del repositorio remoto en el que quieres trabajar.</li>
  <li><code>git pull</code>: Descarga los cambios más recientes del repositorio remoto y los fusiona con tus cambios locales.</li>
  <li><code>git push</code>: Sube tus cambios locales al repositorio remoto.</li>
  <li><code>git push &lt;remote&gt; &lt;branch&gt;</code>: Sube los cambios locales de la rama especificada al repositorio remoto especificado. Por ejemplo, git push origin main.</li>
  <li><code>git pull --rebase</code>: Descarga los cambios más recientes del repositorio remoto y los fusiona con tus cambios locales mediante un rebase en lugar de un merge.</li>
</ul>
<h2>Git Branching y Merging</h2>
<p>Para trabajar con ramas en Git, podemos utilizar los siguientes comandos:</p>
<ul>
  <li><code>git branch &lt;nombre&gt;</code>: Crea una nueva rama con el nombre especificado.</li>
  <li><code>git checkout &lt;nombre de la rama&gt;</code>: Cambia al branch con el nombre especificado.</li>
  <li><code>git merge &lt;nombre del branch&gt;</code>: Fusiona los cambios del branch especificado con el branch actual.</li>
  <li><code>git branch -d &lt;nombre rama&gt;</code>: Elimina la rama especificada.</li>
  <li><code>git branch -D &lt;nombre rama&gt;</code>: Elimina la rama especificada forzadamente.</li>
  <li><code>git checkout -b &lt;nombre rama&gt;</code>: Crea una nueva rama con el nombre especificado y cambia a ella.</li>
</ul>
<h2>Git Tags</h2>
<p>Un tag en Git es una referencia a un commit específico en la historia de un repositorio. Podemos crear tags con los siguientes comandos:</p>
<ul>
  <li><code>git tag &lt;name&gt;</code>: Crea un tag en el commit actual.</li>
  <li><code>git tag -a &lt;text&gt; -m "&lt;text&gt;"</code>: Crea un tag anotado en el commit actual.</li>
  <li><code>git show &lt;nombre del tag&gt;</code>: Muestra los datos de un commit con el nombre del tag especificado.</li>
</ul>
<h2>Git Stash</h2>
<p>Git stash es una herramienta que nos permite guardar cambios en una rama sin hacer commit y recuperarlos en otro momento. Podemos utilizar los siguientes comandos:</p>
<ul>
  <li><code>git stash</code>: Guarda los cambios en un baúl temporal.</li>
  <li><code>git stash list</code>: Muestra una lista de todos los stash guardados.</li>
  <li><code>git stash pop</code>: Carga el stash más reciente y lo elimina del baúl.</li>
  <li><code>git stash clear</code>: Elimina todos los stash guardados.</li>
  <li><code>git stash apply stash@{&lt;número&gt;}</code>: Devuelve a un stash en particular.</li>
  <li><code>git stash drop stash@{&lt;número&gt;}</code>: Elimina un stash en particular.</li>
  <li><code>git stash show stash@{&lt;número&gt;}</code>: Muestra información sobre un stash en particular.</li>
  <li><code>git stash save "&lt;text&gt;"</code>: Guarda los cambios en un stash con una etiqueta.</li>
  <li><code>git stash list --stat</code>: Muestra información sobre los stash guardados.</li>
</ul>
<h2>Git Rebase</h2>
<p>Git Rebase permite reorganizar la historia de un proyecto, alterando la secuencia de confirmaciones en una rama, para hacer que la historia sea más clara y legible:</p>
<ul>
<li><code>git rebase -i &lt;commit&gt;</code>: Inicia un rebase interactivo, que permite reordenar, editar o eliminar commits.</li>
<li><code>git rebase &lt;branch&gt;</code>: Aplica los cambios de la rama especificada en la rama actual.</li>
<li><code>git rebase --continue</code>: Continúa con el rebase después de solucionar conflictos.</li>
<li><code>git rebase --abort</code>: Aborta el rebase y vuelve al estado anterior.</li>
<li><code>git rebase --skip</code>: Descarta el commit actual en el rebase y pasa al siguiente.</li>
<li><code>git rebase --onto &lt;nueva_base&gt; &lt;vieja_base&gt;</code>: Crea un nuevo árbol de cambios basado en una rama diferente a la actual.</li>
<li><code>git rebase -p</code>: Pasa los cambios en las ramas de padres a los commits en el rebase, manteniendo la información original de los padres.</li>
<li><code>git rebase -s &lt;strategy&gt;</code>: Utiliza una estrategia de merge específica para el rebase (por ejemplo, `recursive` o `octopus`).</li>
</ul>
<h2>Git Alias</h2>
<p>Git alias es una funcionalidad de Git que permite crear atajos o abreviaciones para comandos de Git largos y frecuentemente usados.</p>
<ul>
<li><code>git config --global alias.s "status --short"</code>: Crea un alias para ejecutar el comando <code></li>
<ul>
<li>status --short</code>.</li>
</ul>
<li><code>git config --global alias.lg "log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(white)%s%C(reset) %C(dim white)- %an%C(reset)%C(bold yellow)%d%C(reset)' --all"</code>: Crea un aliaspara ejecutar el comando de Git Log de forma cuqui <3.</li>
</ul>




