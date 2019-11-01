/*
Anytime a constructor function creates a new object, that object
is said to be an instance of its constructor. JavaScript gives a
 convenient way to verify this with the instanceof operator.
 instanceof allows you to compare an object to a constructor, 
 returning true or false based on whether or not that object 
 was created with the constructor.
  Here's an example:

let Bi
*/



let Bird = function(name, color) {
  this.name = name;
  this.color = color;
  this.numLegs = 2;
}

let crow = new Bird("Alexis", "black");

crow instanceof Bird; // => true
console.log(crow);
/*
let cow ={
  this.name = "MasterCora";
  this.color = "Selfish";

}

cow instanceof Bird; // cow is not the instanc of Bird Constraucor

*/

function House(numBedrooms) {
  this.numBedrooms = numBedrooms;
}

let myHouse =new House(5);
myHouse instanceof House;
console.log(myHouse);
