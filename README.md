# javascript-test-0003-final-13280-kanta
Final Project Assignment - This repository contains the complete final project code and documentation.


let lines = 6;
function Pattern(lines){
  for(let i=0;i<=lines;i++){
    let num = i%2 === 0 ? 0 : 1;
        for(let j=1; j<=i;j++){
            result = num + result;
            num = num === 1 ? 0 : 1;
        }
        return result;
    }
  }
console.log(Pattern(lines));
