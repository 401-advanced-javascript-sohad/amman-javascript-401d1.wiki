**NOTES - INHERITANCE**

**Inheritance**
Link to MDN Reference Article on Codeburst Is a mechanism in which one object acquires all the properties and behaviors of another object. In javascript this is accomplished using prototypes.

**Delegation/Differential Inheritance**
New objects first check for their own properties but afterwards they will continue to look for the specified prototype chain. This is called method delegation. It preserves resources by allowing methods(prototypes) to be shared by multiple objects as needed.

##Concatenative Inheritance/Cloning/Mixins The process of copying the properties from one object to another, without retaining a reference between the two objects.

**Functional Inheritance**
Functional inheritance uses a factory function and then tacks on new properties using concatenative inheritance.

**Delegation (Delegate Prototypes)**
An object that serves as the base for another object.


**Object Literal Syntax**
The object containing key value pairs. Allows you to add multiple key: value pairs at once.

**Constructed Object Syntax**
Declares a function as a variable and then adds properties one by one by calling the function. It is unusual to commonly use this method.

Types :-
* string
* number
* boolean
* null
* undefined
* object