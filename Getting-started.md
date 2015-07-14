# Getting started
For labeling function you need to include the library labeling.min.js
```HTML
<script type="text/javascript" src="your/folder/labeling.min.js"></script>
```

Then you need to initialize the enviroment in your HTML with the attribute **env** or **data-env**
```html
<form env="formEnv"></form>
```

Then you must declare the **model** with **Javascript** with the name of the enviroment
```JavaScript
model.export('formEnv', {
    title: 'Welcome to my form'
});
```

Declares the binding with the tag **{{nameOfTag}}** **(Note: must be within a label and not as plain text)**
```html
<form env="formEnv">
    <h2>{{title}}</h2>
</form>
```
You will see:
```html
<form env="formEnv">
    <h2>Welcome to my form</h2>
</form>
```
Now add elements to the **label or data-label** attribute and input attribute for **bind or data-bind**
```html
<form env="formEnv">
    <h2>{{title}}</h2>
    <input type="text" placeholder="Your name" bind="name" />
    <button label="buttonChange">Change!</button>
</form>
```
Then you must declare the **controller** with **Javascript** with the name of the enviroment
```JavaScript
model.export('formEnv', {
    title: 'Welcome to my form',
    name: ''
});
controller.export('formEnv', function(labels){
    var thisModel = this;
    labels.buttonChange.click(function(){
        thisModel.title = 'Welcome '+thisModel.name;
    });
});
```
Clicking on the button will change the title: 'Welcome to my form' a 'Welcome [inserted into the input name]'