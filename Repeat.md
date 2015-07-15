# Repeat attribute
The repeat attribute causes the element to repeat as have elements in the array whose name is the content of this attribute can be used for this **repeat** and **data-repeat**
```HTML
<ul env="repeatEnv">
    <li repeat="array"><span>{{name}}:</span><span>{{age}} years old</span></li>
</ul>
```
```JavaScript
model.export('repeatEnv', {
    array: [{
        name: 'Emily',
        age: 14
    },{
        name: 'Jonh',
        age: 21
    }]
});
```
Result:
```HTML
<ul env="repeatEnv">
    <li repeat="array"><span>Emily:</span><span>14 years old</span></li>
    <li repeatchild><span>Jonh:</span><span>21 years old</span></li>
</ul>
```