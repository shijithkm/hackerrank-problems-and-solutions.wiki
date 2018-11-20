 // Array to store count of zeroes 
 let noOfZeroesLeft = [];
 let noOfZeroesRight = [];
 let line = '11111111110';
 let arr = line.split("");
 let n = arr.length;
 let i = 0;
 let lcount = 0; 
 let rcount = 0; 
 let minMoves = 0; 

 // Count number of zeroes 
 // on right side of every one. 
 noOfZeroesRight[n - 1] = 1 - arr[n - 1]; 
 for (let i = n - 2; i >= 0; i--)  
 { 
     noOfZeroesRight[i] = noOfZeroesRight[i + 1]; 
     if (arr[i] == 0) {
         noOfZeroesRight[i]++; 
      }
 } 
 // Count number of zeroes 
 // on right side of every one. 
 noOfZeroesLeft[0] = 1 - arr[0]; 
 for (let i = 1; i < n; i++)  
 { 
    noOfZeroesLeft[i] = noOfZeroesLeft[i - 1]; 
     if (arr[i] == 0) {
        noOfZeroesLeft[i]++; 
      }
 } 
 // Count total number of swaps by adding number 
 // of zeroes on right side of every one. 
 for (i = 0; i < n; i++)  
 { 
     if (arr[i] == 1) {
         lcount += noOfZeroesRight[i]; 
     }
 } 
 // Count total number of swaps by adding number 
 // of zeroes on left side of every one. 
 for (i = 0; i < n; i++)  
 { 
     if (arr[i] == 1) {
         rcount += noOfZeroesLeft[i]; 
     }
 } 
 
 minMoves = (lcount < rcount)? lcount : rcount;

 console.log('lcount',lcount);
 console.log('rcount',rcount);
 console.log('minMoves',minMoves);
