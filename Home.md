Welcome to the JS_Test wiki!

function baseFlat(arr,depth,result) {
 
  if(arr == null) {
    return;
  }
  
  for(let item of arr) {
    if(depth > 0. && Array.isArray(item)) {
      if(depth > 1) {
      baseFlat(item , depth-1,result); 
    } else {
      result.push(...item);
    }
    } else {
      result[result.length] = item;
    }
    
    
  }
  return result;
}

baseFlat([1,2,[3,4]],2,[])