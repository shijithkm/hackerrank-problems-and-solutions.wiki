let n = 10;
let a=[6,1];
let b=[8,2]
console.log('Before');
console.log(a,b);

// sort the array 

let l = a.length-1;
for(let i=0;i<l;i++){
  for(let j=i+1;j<=l;j++){
			if(a[i] > a[j]){
      let temp1 = a[i];
      let temp2 = b[i];
      a[i] = a[j];
      a[j] = temp1;
      
      b[i] = b[j];
      b[j] = temp2;
      }
  }
}

console.log('After');
console.log(a,b);


let span = [];
let len = a.length;
let diff = 0;
for(let i = 1; i < len; i++) {
  diff = a[i] - b[i - 1];
  console.log('diff',diff);
  if(diff > 0) span.push(diff);
}
span.sort((a, b) => {
  return b - a;
});
console.log(span);
console.log("--------------- Biggest Span ---------------")
console.log(span[0]);
