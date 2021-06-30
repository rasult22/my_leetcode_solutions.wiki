Given an integer `x`, return true if `x` is palindrome integer.

An integer is a **palindrome** when it reads the same backward as forward. For example, `121` is palindrome while `123` is not.

 

**Example 1:**  

`Input: x = 121`  
`Output: true `  
**Example 2:**  


`Input: x = -121`  
`Output: false`  
`Explanation: From left to right, it reads -121. From right to left, it becomes 121-. Therefore it is not a palindrome.`  
**Example 3:**  
`Input: x = 10`  
`Output: false`  
`Explanation: Reads 01 from right to left. Therefore it is not a palindrome.`    
**Example 4:**  

`Input: x = -101`  
`Output: false`  
 

**Constraints:**  
`-231 <= x <= 231 - 1`


**Solution:**  
```JavaScript
/**
 * @param {number} x
 * @return {boolean}
 */
var isPalindrome = function(x) {
    
    if(x < 0) return false
    
    const xString = new String(x)
    
    // Diffirent strategies for even and odd length
    if(xString.length % 2 != 0){
        let last = xString[xString.length - 1]
        let first = xString[0]

        if(first === last) {
            // if number length is equal or lower than 3, then its Palindrome
            if(xString.length <= 3) return true

            // test if all the numbers in the middle are same
            let compareNum = xString[1]
            for(let i = 1; i < xString.length - 1; i++){
                if(xString[i] !== compareNum) return false
            }
            return true

        } else {
            return false
        }    
    }
    
    const arr1 = []
    const arr2 = []
    
    for(let i = 0; i < xString.length; i++) {
        if(i < xString.length / 2) {
            arr1.push(xString[i])    
        } else {
            arr2.push(xString[i])
        }
    }
    return arr1.join() === arr2.reverse().join()
};
```


**Results:**  
![Speed Result](https://i.ibb.co/cJMmpWh/image.png)