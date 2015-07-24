El atributo "repeat" indica que el elemento se repita tantas veces como elementos tenga el arreglo del modelo indicado en el atributo, los atributos que se usan para esto son: **repeat** y **data-repeat**
```HTML
<ul env="repeatEnv">
    <li repeat="array"><span>{{nombre}}:</span><span>{{edad}} años</span></li>
</ul>
```
```JavaScript
model.export('repeatEnv', {
    array: [{
        nombre: 'Emily',
        edad: 14
    },{
        nombre: 'Jonh',
        edad: 21
    }]
});
```
Resultado:
```HTML
<ul env="repeatEnv">
    <li repeat="array"><span>Emily:</span><span>14 años</span></li>
    <li repeatchild><span>Jonh:</span><span>21 años</span></li>
</ul>
```