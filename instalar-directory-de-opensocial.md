origen : google drive > notas-2021-opensocial   capitulo : rsumen de como instalar opensocial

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
 esos son los pasos..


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
 sudo apt-get update

sudo add-apt-repository ppa:ondrej/php
      Pulse [ENTRAR] para continuar o Ctrl+C para cancelar la adición.........AQUI HAY QUE puLSAr LA TECLA enter
apt-get update
