As of version 2.6.1 you can edit viewmodel/binding values from the console. This only works when the property of the viewmodel is a observable.
Make sure the option is checked:
![Example - editbinding](https://raw.github.com/timstuyckens/chromeextensions-knockoutjs/master/wiki/options-shouldAddEditMethods.jpg)

Then you will have 3 extra methods in pages that use knockoutjs. Each method has autocompletion.
* editBinding
This is shorthand for the following:
```javascript
ko.bindingProvider.instance.getBindings($0,ko.contextFor($0));
```
Example:
![Example - editbinding](https://raw.github.com/timstuyckens/chromeextensions-knockoutjs/master/wiki/demo-editbinding.png)

* edit$data
This is shorthand for the following
```javascript
ko.contextFor($0).$data;
```
Example:
![Example - editbinding](https://raw.github.com/timstuyckens/chromeextensions-knockoutjs/master/wiki/demo-editdata.jpg)
* edit$root
This is shorthand for the following
```javascript
ko.contextFor($0).$root;
```
Example:
![Example - edit$data](https://raw.github.com/timstuyckens/chromeextensions-knockoutjs/master/wiki/demo-editroot.jpg)