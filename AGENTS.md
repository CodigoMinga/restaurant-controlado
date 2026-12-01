# Restaurant controlado

Es un software para gestion de restaurantes. Realizado en Laravel. 
Contiene varios modulos entre ellos gestion de mesas, pagos, etc.

# Infraestuctura local

Para desarrollo local contaremos con una imagen docker con nginx y todo lo necesario para el setup de desarrollo. En local trabajaremos con localhost:8090

# Infraestuctura productiva

En produccion utilizaremos una imagen docker para la app con nginx sin base datos directamente. La bd correra en otro contenedor con Mysql y su propio sistema de archivos para que no se pierda. En produccion de momento el entry point sera la ip del server que lo ejecute en ese momento