# Welcome to the C-to-Ruby- wiki!


***
# Pruebas de documentación mediante la wiki de github
1. Se utilizarán para comprobar la facilidad de documentación mediante esta herramienta
1. Comprobaremos el tiempo empleado en manejarla con cierta soltura
1. Veremos que ventajas ofrece, frente a la documentación on-line

***

vie oct 12 01:25:31 CEST 2018

***

En el fichero **myapp.rb** definimos la clase que constituirá la aplicación,
a cotinuación mostramos la clase **MyApp**:

```ruby
class MyApp
 def call env
      [200, {"Content-Type" => "text/html"}, ["#{Time.now} Bienvenidos a Rack" ]]
 end
end
```

Ahora veamos cómo hay que solicitar la instanciación de nuestra nueva clase en el fichero **config.ru**

```ruby
require './myapp.ru'
run MyApp.new
```

Lanzaremos la aplicación ejecutando la siguiente órden:

**$ ruby config.ru**





***
