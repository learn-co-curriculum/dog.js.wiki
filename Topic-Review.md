## Objectives

1. Assign properties to an object using a constructor. 
2. Define methods using the prototype. 

## Setup

This is a short lab - simply have the lab forked and cloned and you'll be ready to go. As you build, it may be helpful to build out the equivalent `Dog` class in Ruby. 

## Overview

To begin, we have the following code stubbed out - a constructor for `Dog` and some methods assigned to the prototype. 

```javascript
function Dog(/* args go here */){
  // assign the name and age properties here
}

Dog.prototype.ageInYears = function() {
};

Dog.prototype.ageInDays = function() {
};

Dog.prototype.ageInDogYears = function() {
};
```

We're building towards an interface where we could create a new instances of Dogs so that each one has an individual name and age. 

```javascript
var fido = Dog.new("Fido", 7)
fido.name
> "Fido"
fido.age
> 7
```


