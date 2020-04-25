ahora que ya tenemos nuestro environment listo y funcionando el server 

vamos a realizar unas ediciones, cambios o modificaciones en un button .

en gulpfile la variable Sass  llamada varSass = /**.scss

se compóne de todos los files que tienen la extension .scss

me voy a al folder /socialbase/components/init 

y abro el file   _variables.scss

line 225    $btn-default-color:              $default-color !default;

y cambio, reemplazo, modifico la variable $default-color 

por la palabra red .

queda asi      $btn-default-color:              red !default;

con este cambio se producen alteraciones en los botones buttons que estan en 

esta url, la de mi browser, http://localhost:5000/tables.html

alli hay 7 buttons y son modificados de una solita vez..cada button 

tiene ahora el texto en color ROJO..



