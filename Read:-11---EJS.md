* you can stack npm i -S calls, like npm i -S express cors ejs.

***

* set up is similar to a basic server.js, however requires ejs, and sets up views for the index. Index is called by filename, not path.

*  opening and closing ejs tags in the index.ejs file: <%=a your_stuff_here %>

* This is the server.js block example for injecting text in with EJS

`app.get('/', function(request, response) {`
-
`--response.render('index', {`
-
`----foo: ['bar','']`
-
`--});>`
-
`});`
-
* This is the server.js block example for injecting an array in with EJS

In server.js:

`app.get('/', function(request, response) {`
-
`--response.render('index', {`
-
`----people: [`
-
`------{ name: 'dave' },`
-
`------{ name: 'jerry' }`
-
`----]`
-
`--});`
-
`});`
-
In index.ejs:

`<ul>`
-
`--<% for (let person of people) { %>`
-
`--<li><%= person.name %></li>`
-
`--<% } %>`
-
`</ul>`
-

* This is the index.ejs block example for using if/else with EJS

`<ul>`
-
`--<% for (let person of people) { %>`
-
`----<% if(person.name === 'dave') { %>`
-
`------<li>This is definitely <%= person.name %></li>`
-
`----<% } else { %>`
-
`------<li>This is definitely  <%= person.name %></li>`
-
`----<% } %>`
-
`--<% } %>`
-
`</ul>`
-