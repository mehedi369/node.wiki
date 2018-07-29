``1. **What is node.js?**
> Node.js is a JavaScript runtime built on Chrome's V8 JavaScript engine. Chrome's V8 engine is written in c++. So, node.js helps us to write javascript on the browser and also in the console or terminal. Now, we have the ability to make a server and run it from the terminal using node.js which is much flexible and easy and also there are a lot of JavaScript developer's are available for helping out on any kind of problem.

2. **What is the difference between javascript and node.js?**
> There is no enough difference between the node.js and JavaScript. It is basically helps us to write javascript on server. The creator of node.js adopt JavaScript syntax to write server side program. In front-end development we mainly write JavaScript for the browser's only but with the help of the node.js we can now create server applications which have the ability to mess with the file system. In browser we have the objects like "window" and "document" but in node we have the same things that names as "global" and "process".     

3. **Why node.js is so popular?**
> Node.js is so popular because of it's event-driven functionality. You know what everything is a event like a mousePressed, input, close, open, read, write etc. So, being a event driven system node is so, popular. Node also use non-blocking I/O(Input/Output) which is pretty nice feature. 
`Example of non-blocking:`
`let getUser = require('./getUser');`
 `getUser("123", function(user1){`
    `console.log('user1', user1);`
`});`
 `getUser("123", function(user1){`
    `console.log('user1', user1);`
`});`
`let sum = 2 + 1;`
`console.log("The sum is " + sum);`

4. ****