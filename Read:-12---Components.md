Partials come in handy when you want to reuse the same HTML across multiple views. Think of partials as functions, they make large websites easier to maintain as you don’t have to go and change a piece of text in every page it appears in. Instead, you define that reusable bundle of code in a file and include it wherever you need it.

WOW, sounds like Handlebars.

These are great for nav bars across web pages, list items pulled from the same object, and plenty of others.

For example,

`<!-- views/home.ejs -->`  
    `<!DOCTYPE html>`  
    `<html>`  
    `<head>`  
        `<meta charset="utf-8">`  
        `<title>Node.js Blog</title>`  
        `<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css">`  
        `<style>`  
            `body {`  
                `padding-top: 20px;`  
                `padding-bottom: 20px;`  
            `}`  
            `.jumbotron {`  
              `margin-top: 10px;`  
            `}`  
        `</style>`  
    `</head>`  
    `<body>`  
        `<div class="container">`  
            `<%- include('partials/navbar') %>`  
            `<div class="jumbotron">`  
                `<h1>All about Node</h1>`  
                `<p class="lead">Check out our articles below!</p>`  
            `</div>`  
            `<div class="row">`  
                `<div class="col-lg-12">`  
                    `<div class="list-group">`  
                      `<!-- loop over blog posts and render them -->`  
                      `LIST_OF_POSTS`  
                    `</div>`  
                `</div>`  
            `</div>`  
            `<%- include('partials/footer') %>`  
        `</div>`  
    `</body>`  
    `</html>`  