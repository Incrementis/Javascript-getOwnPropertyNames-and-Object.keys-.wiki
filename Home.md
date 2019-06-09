# Welcome to the Javascript-getOwnPropertyNames-and-Object.keys- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-methods-on-prototypes-/wiki)|
[NEXT PROJECT  :arrow_forward: ](#)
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

🔖 the difference between both methods is that _**Objec.keys**_ should not return non enumerable properties.
This could be set to _**true**_ or _**false**_ with e.g. the javascript method [_**Object​.define​Property**_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperty).
A use for such feature could be the desire to define which properties are iterable when e.g. using an [_**for...in loop**_](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Statements/for...in).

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



STILL IN WORK!