# Información del back-end

Para este ejercicio hubo que desarrollar una APIREST, la cual en este caso con expres.js en conjunto con una base de datos SQL entregada por Bsale.

A continuación se muestra el arbol de directorios de la aplicación (solo back-end)

```sh
   src
    │   app.js                        // Se encarga de arrancar el servidor
    │   dataBase.js                   // Se encarga de crear la conexión a la base de datos
    │   
    │           
    └───routes
            bsaleApi.js               // Se encarga de las rutas para la API y la base de datos
   ```

## Cómo funciona cada archivo

### app.js

Se encarga de arrancar el servidor, con express esto resulta algo de rutina, declaramos las variables que necesitamos para hacer la conexión, declaramos el puerto, en este caso en el puerto 8000. Además, si ```sh process.env.PORT ``` no esta definido, en esta oportunidad, heroku le asignará un puerto.

Con static la carpeta '/public' quedará accesible para que el servidor la pueda servir.

Finalmente con el listener sabremos el estado del servidor.

```sh
const express = require('express')
const path = require('path')
const app = express()
const port = process.env.PORT || 8000

//Static
app.use(express.static(path.join(__dirname, 'public')))

//Routes
app.use("/bsaleApi", require('./routes/bsaleApi'))

app.use(express.json())

//Listener
app.listen(port, () => console.log("app running at port: "+port))
```













```sh

```


