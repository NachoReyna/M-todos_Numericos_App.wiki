Clonacion del repositorio.

$ git clone [ruta del repositorio desde github]

pip install virtualenv y pip install virtualenvwrapper-win

Vamos a ir a la url https://www.python.org/downloads/mac-osx/ , seleccionamos el ultimo release de python en su version 3, y descargamos la versión ejecutable del instalador, a continuación ejecutamos el instalador:


Al finalizar la instalación tendremos python 3 instalado en nuestro sistema.

instalacion alernativa usando brew
Una alternativa de instalación es usar brew, para ello puedes hacer:

brew update
brew install python3
Usualmente las instalaciones de mac vienen con la version de python 2.7, asi que es muy posible que nuestro ejecutable de python 3 se encuentre en el ejecutable python3

Mac OS X trae Python 2.7 instalado por defecto, por lo que el ejecutable python apunta a esta version, para ejecutar python 3.6 se debe ejecutar con python3

instalar virtualenv y virtualenvwrapper
Ejecute los comandos

pip install virtualenv
pip install virtualenvwrapper
Una vez instalado, debemos editar el archivo ~/.bashrc (o ~/.zshrc si usa zsh) y agregar lo siguiente al final el archivo:

export WORKON_HOME=~/.virtualenvs
source /usr/local/bin/virtualenvwrapper.sh