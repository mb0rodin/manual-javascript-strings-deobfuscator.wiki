# The simple way to use
Replacing the code with the result of its execution
![](https://github.com/mb0rodin/manual-javascript-strings-deobfuscator/raw/master/images/1.gif)

# The complicated way to use
Add a decoder to the context and execute it for decoding strings.
### Sample:
```javascript
var items = ["!"," ","$$$$$","Hello","World","####","%%%%","#$#4dg"];

function decode(index){
    return items[index];
}

function getText(){
    return decode(3) + decode(1) + decode(4) + decode(0);
}

console.log(getText())
```
In this case, you can add to the context all code before console.log

### Like this:
![](https://github.com/mb0rodin/manual-javascript-strings-deobfuscator/raw/master/images/simple1.gif)

Or you can add to context just decoder

### Like this:
![](https://github.com/mb0rodin/manual-javascript-strings-deobfuscator/raw/master/images/simple2.gif)

### Example of use:
![](https://github.com/mb0rodin/manual-javascript-strings-deobfuscator/raw/master/images/2.gif)