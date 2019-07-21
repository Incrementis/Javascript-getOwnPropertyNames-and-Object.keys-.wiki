# Welcome to the Javascript-getOwnPropertyNames-and-Object.keys- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-methods-on-prototypes-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-storing-private-data-/wiki)
***

Javascript methods [_**Objec.keys**_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/keys) and [_**Object.getOwnPropertyNames**_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/getOwnPropertyNames) should return an array of an object`s property names.

An example follows:

```javascript

function myClass()
{
    this.X = 1;
    this.Y = 2;
}

//Instance object
myObject = new myClass();


//Outputs: ["X", "Y"]
console.log(Object.keys(myObject));

//Outputs: ["X", "Y"]
console.log(Object.getOwnPropertyNames(myObject));

```

Both methods shouldn't return the object's prototype property names.

A second listing follows:

```javascript

function myClass()
{
    this.X = 1;
    this.Y = 2;
}

//Defining a prototype attribute
myClass.prototype.Z = 3;

//Instance object
myObject = new myClass();


//Outputs: ["X", "Y"] - the prototype property name "Z" is not included 
console.log(Object.keys(myObject));

//Outputs: ["X", "Y"] - the prototype property name "Z" is not included
console.log(Object.getOwnPropertyNames(myObject));

```

🔖 A difference between both methods is that _**Objec.keys**_ should not return non enumerable properties.
This could be set to _**true**_ or _**false**_ with e.g. the javascript method [_**Object​.define​Property**_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperty).
A use for such feature could be the desire to define which properties are iterable when e.g. using a [_**for...in loop**_](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Statements/for...in).

A third code snippet follows based on the second one:

 ```javascript

function myClass()
{
    this.X = 1;
    this.Y = 2;
}

//Defining a prototype attribute
myClass.prototype.Z = 3;

//Instance object
myObject = new myClass();

//Changing enumerability of property "X" from myObject to false
Object.defineProperty(myObject,"X",
{
	enumerable: false
});


//Outputs: ["Y"]
console.log(Object.keys(myObject));

//Outputs: ["X", "Y"]
console.log(Object.getOwnPropertyNames(myObject));

```

## Content
The user interaction part could look like the content as seen below by starting "**index.html**" in a web browser and interacting with its features.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-getOwnPropertyNames-and-Object.keys-/blob/master/wiki_images/Figure1.gif)

* First 🅱️utton allows to load a file. In this case it should be the "**keys.txt**" 

* 🅱️ utton "_LOAD_" loads the pre prepared content of the file "**keys.txt**"

* 🅱️ utton "_REFRESH_" reloads the current web page

* 🅱️ utton "_SHOW ALL_" uses _**Object​.get​OwnProperty​Names**_ to show in area "_myInstance Keys_" the properties of the instance _**myInstance**_ which were set by loading the file "**keys.txt**"

* 🅱️ utton "_SHOW PARTLY_" uses _**Object.keys**_ 

### File keys.txt
* Within the file every row is a property.

* The first column describes if the property is defined directly or in protoytpe.

* Second column describes the name of the property.

* Third column describes the value of the property.

* Fourth column is only needed if the property is not defined in prototype and defines the enumerability.

To use the project just download the files and execute "**index.html**". Note that all files(folder "**wiki_images**") should be placed in the same folder so that the functionality of the code is guaranteed.