### model.export(nombreDelEnv, datosPublicos, datosPrivados)

El modelo, es el modulo de labeling encargado de contener las variables de un entorno(enviroment), de tal manera que puede ser importada en cualquier lado, esta tiene 2 tipos de almacenamiento:
* Publico: Accesible de la manera tradicional.
* Privado: Accesible mediante los metodos get y set del modelo publico.

"export" es el método para inicializar el modelo por medio de el nombre del "env".

**nombreDelEnv(String)**
* **String:** Este parámetro está dado por medio del "env" que lo contiene.

**datosPublicos(Object)**
* **Object:** Este parámetro es un objecto con los atributos públicos del modelo, y que serán heredados por el "this" del controlador.

**datosPrivados(Object)**
* **Object:** Este parámetro es un objecto que sera privado, de manera que solo podrán ser usados mediante los métodos "**get**" y "**set**".

Ejemplo:

```JavaScript
model.export('Env', {
    value: 'public value'
}, {
    value: 'private value'
});
controller.export('Env', function(){
    console.log(this.value); // => 'public value'
    console.log(this.get('value')); // => 'private value'

    this.set('new', 'new value');
    console.log(this.get('new')); // => 'new value'
});
```

### model.import(nombreDelModelo)
"import" es un método que permite acceder a un modelo especifico desde cualquier lugar.

**nombreDelModelo(String)**
* **String:** Este parámetro es el nombre del modelo que quiere ser importado.

```JavaScript
var model = model.import('Env'); // => {value: 'public value', get: function..., set: function...}
console.log(model.value); // => 'public value'
console.log(model.get('value')); // => 'private value'
```