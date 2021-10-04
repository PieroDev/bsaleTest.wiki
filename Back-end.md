<div id="top"></div>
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

Se encarga de arrancar el servidor, con express esto resulta algo de rutina, declaramos las variables que necesitamos para hacer la conexión, declaramos el puerto, en este caso en el puerto 8000. Además, si ``` process.env.PORT ``` no esta definido, en esta oportunidad, heroku le asignará un puerto.

Con static, la carpeta '/public' quedará accesible para que el servidor la pueda servir.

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

### dataBase.js

Se encarga de generar la conexión con la base de datos SQL mediante las credenciales entregadas para el ejercicio.
En caso de que la conexión falle, devolverá un error, de lo contrario, indicará que la conexión fue exitosa

```sh
const mysql = require('mysql')

const sqlConn = mysql.createConnection({
    host: "mdb-test.c6vunyturrl6.us-west-1.rds.amazonaws.com",
    user: "bsale_test",
    password: "bsale_test",
    database: "bsale_test",
})
//Check connection
sqlConn.connect(error =>{
    if(error) throw error;
    console.log('Server (database) is running')
})

module.exports = sqlConn
```

### bsaleApi.js

Este archivo se encarga de manejar las rutas para que la api pueda hacer las peticiones al servidor.

Gracias a express y Router() podemos generar las rutas para administrar las rutas.

En este archivo hay distintas rutas, las cuales hacen distintas peticiones a la base de datos y retorna la información en caso de que sea exitoso.

#### Ejemplo de ruta:

En este caso, se maneja la ruta ``` /category/all ``` y se genera una petición a la DB. La cual en este caso retornará todas las categorias existentes en ella.

```sh
router.get('/category/all', (req, res) => {
    sqlConn.query("SELECT * FROM category", 
    (err, rows) =>{ 
        if(err){
            console.log(err)
            res.json({status: false})
        }
        else{
            res.json(rows)
        }
    })
})
```
Todas las demás rutas se comportan de una manera similar, cambiando que peticiones hagan a la base de datos.

<p align="right">(<a href="#top">Volver al inicio</a>)</p>




