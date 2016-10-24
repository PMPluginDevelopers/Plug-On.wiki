Step one is to create a new class extending *\plugon\module\Module* (reference: [ExampleModule](https://github.com/PMPluginDevelopers/Plug-On/tree/master/src/plugon/module/example/ExampleModule.php))
The name of the Module is important because it will define the path how it's accessed. If code below produces *true* then link to access this page will be **www.example.com/_example_**
```php
ExampleModule::getName() === 'example'
```

Step two is to register this module.
```
\plugon\registerModule(new ExampleModule(""));
```