Answer: easy

Create a new class extending *\plugon\module\Module* (reference: [ExampleModule](https://github.com/PMPluginDevelopers/Plug-On/tree/master/src/plugon/module/example/ExampleModule.php))
The name of the Module is important because it will define the path how it's accessed. If code below produces *true* then link to access this page will be **www.example.com/example**
```php
ExampleModule::getName() === 'example'
```

Register this module.
```
\plugon\registerModule(new ExampleModule(""));
```