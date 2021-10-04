<div id="top"></div>

# Informacion respecto al front-end

A continuación se muestra el arbol de directorios de la aplicación (solo front-end)

```sh
   src
    │   
    │──public
       │   cartList.html            // Página estática que muestra la lista de tu carro de compras
       │   index.html               // Página estática principal del proyecto
       │
       ├───img                      // Carpeta con distintas imagenes que utiliza el sitio
       │       
       ├───scripts
       │       cartList.js          // Scripts con distintas funcionalidades para la pagina de carro de compras
       │       index.js             // Scripts con distintas funcionalidades para la pagina principal del sitio
       │       
       └───styles
               index.css             // Estilos para el sitio
               spinner.css           // Estilos para spinner (Elemento que indica la carga del sitio)
```

## Cómo funciona cada archivo

### Carpeta ``` 'public/' ```

Los archivos ``` 'public/index.html' ``` y ``` 'public/index.html' ``` son páginas estaticas, las cuales serán actualizadas
con información los archivos en la carpeta ``` 'scripts/' ```

### Carpeta ``` 'scripts' ```


#### ``` index.js ```

A continuación se explicará que hace cada función de este archivo.


###### ``` getItems()  ```

Genera una solicitud asincrona a la API, retorna una promesa con los datos, en este caso, todos los productos en la base de datos.


###### ``` getProductById(id)  ```

Genera una solicitud asincrona a la API, retorna una promesa con los datos, en este caso, el producto con determinada ``` id ```


###### ``` calculatePagination(data) ```

Calcula la cantidad de paginas se generarán con la cantidad de objetos que hayab en ``` data ```. Además  llama a ``` injectPagination() ``` y 
a ``` injectPage() ```


###### ``` injectPagination() ```

Es la funcion que se encarga de 'renderizar' los elementos de paginación


###### ``` injectPage(data) ```

Es la función principal del proyecto, recibe los datos entregados por la API y los procesa para ser renderizados y mostrados en pantalla.


###### ``` goNext() ``` y ``` goPrev() ```

Encargados de manejar qué pagina se renderizará para el usuario.


###### ``` addToCart(id) ```

Genera una solicitud asincrona a la API, retorna una promesa con los datos, en este caso, el producto con determinada ``` id ``` y lo
agrega al ``` localStorage ```. Luego llama a la función ``` injectCart() ```.


###### ``` injectCart() ```

Se encarga de generar el numero de items en el carrito de compras, también de generar una animación para este.


#### ``` cartList.js ```

Este archivo se encarga de los scripts de la página ``` cartList.html ```

###### ``` injectCartList() ```

Se encarga de renderizar una lista con todos los elementos agregados al carrito de compras previamente.

###### ``` resetCart() ```

Se encarga de vaciar el carrito de compras.















<p align="right">(<a href="#top">Volver al inicio</a>)</p>