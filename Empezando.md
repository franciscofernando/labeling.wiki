Para usar labeling necesitas incluir el archivo labeling.min.js en tu proyecto.
```HTML
<script type="text/javascript" src="your/folder/labeling.min.js"></script>
```

Para inicializar el entorno(enviroment) necesitas añadir a una etiqueta HTML el atributo **env** o **data-env**
```html
<form env="formEnv"></form>
```

Ahora debes inicializar el modelo(model):
```JavaScript
model.export('formEnv', {
    titulo: 'Bienvenido a mi formulario'
});
```

Declara el "data binding" con la etiqueta **{{atributoDelModelo}}** **(Nota: la etiqueta debe ir contenida dentro de una etiqueta HTML como minimo)**
```html
<form env="formEnv">
    <h2>{{titulo}}</h2>
</form>
```
Se vera asi:
```html
<form env="formEnv">
    <h2>Bienvenido a mi formulario</h2>
</form>
```
Ahora añadiremos los atributos **label o data-label** y **bind o data-bind**
```html
<form env="formEnv">
    <h2>{{titulo}}</h2>
    <input type="text" placeholder="Tu nombre" bind="nombre" />
    <button label="buttonChange">Cambiar!</button>
</form>
```
Ahora declararemos el **controlador(controller)** con **Javascript** con el nombre del entorno(enviroment)
```JavaScript
model.export('formEnv', {
    titulo: 'Bienvenido a mi formulario',
    nombre: ''
});
controller.export('formEnv', function(labels){
    var thisModel = this;
    labels.buttonChange.click(function(){
        thisModel.title = 'Bienvenido '+thisModel.nombre;
    });
});
```
Al clickear el boton cambiara el titulo de: 'Bienvenido a mi formulario' a 'Bienvenido [nombre insertado en el input]'