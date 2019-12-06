## From Node.js Reading

Node.js can be used to create servers with JavaScript. Heroku is a cloud Platform as a Service (PaaS) to facilitate the hosting of these servers.

Once the server is deployed, anyone on a browser could reference my computer's IP address and port number to see the contents of my server's page.

## From Heroku Set Up

**After Intro and Set Up,**

Get sample code with a git clone, mine is in my _~/codefellows/301/heroku/_

* % git clone https://github.com/heroku/node-js-getting-started.git
* % cd node-js-getting-started

**Deploy the App**

* % heroku create

This creates the Heroku app (option for a non random name available), a git remote, so Heroku is ready to receive my source code.

* % git push heroku master

Pushes my source code to the Heroku app, expect a big block in Terminal.

**Scaling & Opening**

* % heroku ps:scale web=1

This scales up your app with one instance of a server using a dyno, and it's the only free option with Heroku. It will spin down after a period of inactivity. Someone would need your Heroku password to artificially spin up more dynos at a cost.

* % heroku open

This is a quick way to open your Heroku app.

**Logs**

* % heroku logs --tail

Logs show you everything Heroku and your app have been up to. Initiating, server and dyno paths, listening paths, all are logged. Anytime you refresh or use your app, more logs are created. 