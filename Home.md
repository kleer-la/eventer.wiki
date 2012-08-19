# Desarrollo

Para desarrollar este proyecto, no se utilizará el usuario kleer-la de GitHub.
Cada interesado deberá utilizar su usuario de GitHub (ej.: malaimo) o crear para sí uno nuevo.
***
Una vez creado el usuario y vinculado el key SSH (ver ayuda GitHub) hacer clone del repositorio.

En Linux o iOS:

`$ git clone git@github.com:kleer-la/eventer.git`

o en Windows:

`C:\> git clone git@github.com:kleer-la/eventer.git`

***

Sistema desarrollado con Ruby 1.9.3-p0


Si no está instalado rvm, instalarlo así:

`$ curl -L https://get.rvm.io | bash -s stable`


En el caso de no tener instalada esta versión de Ruby, hacerlo a través del comando:

`$ rvm install 1.9.3`


Crear un gemset específico en rvm:

`$ rvm use 1.9.3`

`$ rvm gemset create keventer`

`$ rvm gemset use keventer`

Linuxeros: si les aparece el problema "rvm is not a function" tienen dos opciones:

a) Sigan estas instrucciones: https://rvm.io/integration/gnome-terminal/

b) Agreguen estas líneas abajo de todo su ~/.bashrc

`if test -f ~/.rvm/scripts/rvm; then`

`[ "$(type -t rvm)" = "function" ] || source ~/.rvm/scripts/rvm`

`fi`



y reabrir la terminal o recargar el script con este comando:
source ~/.bashrc)

y luego:

`$ cd eventer`


Una vez realizado todo esto, entrar al directorio del proyecto y ejecutar:

`$ bundle install --without=production`


Nota: Para poder hacer push al repositorio es necesario solicitar permisos al usuario kleer-la.