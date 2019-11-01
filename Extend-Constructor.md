/* If we want to track diffrent type of objects its will be diffcult if 
we use number objects. Its to need change manually to the
objects. But if we use a constructor that takes parameters
that solve this problem.We make a templete constructor 
function then it can be changed by passiing arguments.
 

//Its will be Static for this reason if we want to change the
other properties it will make sense to us.
let swan = new Bird();
swan.name = "Carlos";                      
swan.color = "white";
*/

function Human(name,charecter){
   this.name = name;
   this.charecter = charecter;
   this.allHumanParts = "same"; 
} 
var access1 = new Human("Rubel","Average");
console.log(access1);

var access2 = new Human("Dorjoy","Excellent");
console.log(access2);  