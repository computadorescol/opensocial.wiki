ver el repo **Gulp**..y luego leer este..

cuando ya hemos instalado **OpenSocial** en local , ya tenemos las dependencias de gulp listas .

También tenemos los folders de molecules.

es necesario dar un : `npm init` para que gulp coloque las carpetas de **node_modules** y **/dist** en 

su puesto y 

las cargue con el demo , que es styleguide , https://styleguide.getopensocial.com/..

Luego de instalar **Gulpjs** y sus dependencies procedemos a correr el  comando , en terminal, 

    `gulp default`

el cual  s e encarga de las tasks ,

y el output es asi  

ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas/web/profiles/contrib/open_social/themes/socialbase$     gulp default
  Deploy config file missing
[06:12:09] Using gulpfile ~/consultas/web/profiles/contrib/open_social/themes/socialbase/gulpfile.js

[06:12:09] Starting 'styles'...

[06:12:09] Starting 'styleguide'...

[06:12:09] Starting 'content'...

[06:12:09] Starting 'scripts'...

[06:12:09] Starting 'scripts-drupal'...

[06:12:09] Starting 'watch:icons'...

[06:12:09] Finished 'watch:icons' after 82 ms

[06:12:09] Starting 'watch:images'...

[06:12:09] Finished 'watch:images' after 150 ms

[06:12:09] Starting 'connect'...

[06:12:09] Starting server...

[06:12:09] Finished 'connect' after 5.94 ms

[06:12:09] Server started http://localhost:5000

[06:12:09] Running server

[06:12:16] Finished 'scripts-drupal' after 7.25 s

[06:12:46] Finished 'content' after 37 s

[06:12:46] Starting 'watch:content'...

[06:12:46] Finished 'watch:content' after 31 ms

[06:12:46] Finished 'styleguide' after 37 s

[06:12:46] Starting 'watch:styleguide'...

[06:12:47] Finished 'watch:styleguide' after 153 ms

[06:12:56] Finished 'styles' after 47 s

[06:12:56] Starting 'watch:styles'...

[06:12:56] Finished 'watch:styles' after 73 ms

[06:13:01] Finished 'scripts' after 52 s


[06:13:01] Starting 'watch:js'...

[06:13:01] Finished 'watch:js' after 107 ms

[06:13:01] Starting 'default'...

[06:13:01] Finished 'default' after 48 μs

aqui ya vemos el server corriendo en puerto 5000.

en el browser escribimos : http://localhost:5000 para ver el index.html  que es el styleguide.
