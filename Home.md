Deployment

***

If a new version of the JS is ready to be deployed the following steps must be taken:
* Log in to the server. 
* Upload the new JS to the server.
* Stop the currently running JS (command: forever list, forever stop PID#)
* Start the new JS up (forever start bot.js)
