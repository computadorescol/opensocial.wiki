origen : google drive > notas-2021-opensocial   capitulo : resumen de como instalar opensocial

RESUMEN DE COMO INSTALAR OPENSOCIAL VERSION 10.0.1 EN DDEV
PASO 1 :        composer create-project    goalgorilla/social_template:dev-master        DIRECTORY --no-interaction

PASO 2 : cd DIRECTORY
        y escribo  : ddev config
                               project name : misocial
               docroot(location) : misocial
            opcion de crear este folder /misocial , le digo : n0
            project type  : drupal 8 
           
PASO 3:             ddev start
PASO 4    :           ddev launch     
PASO 5 :     drupal > instalacion normal porque aparece la pagina con el site del instalador de drupal
 esos son los pasos..del 1 al 5 
ahora tambien hay que colocar estos por si falta
debo instalar drush ...desde root.  asi... composer require drush/drush
  y ya con drush instalado
  entonces  aha          ddev exec drush site:install --account-name=admin --account-pass=admin
y 
        L502X:~/DIRECTORY$ drush -y site-install social --db-url=mysql://root:root@db:3306/social
ese paso de drush es el que da el error 403.forbidden.
y de gran ayuda https://www.digitalocean.com/community/tutorials/how-to-develop-a-drupal-9-website-on-your-local-machine-using-docker-and-ddev-es
fin


cuando da error :+1: 
estos son los pasos cuando da error de este tipo 
Problem 1
    - drupal/core is locked to version 8.9.13 and an update of this package was not requested.
    - drupal/core 8.9.13 requires ext-dom * -> it is missing from your system. Install or enable PHP's dom extension.
  Problem 2
    - embed/embed is locked to version v3.4.13 and an update of this package was not requested.
    - embed/embed v3.4.13 requires ext-curl * -> it is missing from your system. Install or enable PHP's curl extension.
  Problem 3
    - laminas/laminas-feed is locked to version 2.13.1 and an update of this package was not requested.
    - laminas/laminas-feed 2.13.1 requires ext-dom * -> it is missing from your system. Install or enable PHP's dom extension.
 $ sudo apt-get update

$ sudo add-apt-repository ppa:ondrej/php
      Pulse [ENTRAR] para continuar o Ctrl+C para cancelar la adición.........AQUI HAY QUE puLSAr LA TECLA enter
$ sudo apt-get update
$ sudo apt --fix-broken install
si es php 7.3 estos y poner 7.4 si es 7.4
$ sudo apt-get install php7.3-curl php7.3-gd php7.3-intl    php7.3-bcmath php7.3-imap php7.3-json php7.3-mysql php7.3-oauth php7.3-readline  php7.3-bz2 php7.3-mbstring php7.3-opcache php7.3-readline php7.3-xml php7.3-zip
$ sudo a2enmod php7.3



