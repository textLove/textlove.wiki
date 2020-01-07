# Deploy to _Heroku_

<img align="right" width="100px" height="auto" src="https://cdn.worldvectorlogo.com/logos/heroku.svg" alt="Heroku">

Heroku is a free hosting service for hosting small projects. Easy setup and deploy from the command line via _git_.

###### Pros

* Easy setup
* Free

###### Cons

* App has to sleep a couple of hours every day.
* "Powers down" after 30 mins of inactivity. Starts back up when you visit the site but it takes a few extra seconds. Can maybe be solved with [**Kaffeine**](http://kaffeine.herokuapp.com/)

### Install Heroku

1 . Create an account on **[https://heroku.com](https://heroku.com)**. This should be pretty straight forward.
2 . Install the Heroku CLI on your computer: <br/>**[https://devcenter.heroku.com/articles/heroku-cli](https://devcenter.heroku.com/articles/heroku-cli)**. 
Check that you have the `heroku-cli` installed by checking the version number in your terminal:
```bash
heroku --version
```

3 . Connect the `Heroku CLI` to your account by writing the following command in your terminal and follow the instructions on the command line:
```bash
heroku login
```
_Use your credentials from the earlier account creation._

### Create the project

1 . Create a new project, for example a simple `express`-server. You have to have a `package.json` and all your _dependencies_ must be added to this `package.json`. Make sure of this otherwise the app will crash.

2 . Heroku will look for a startup-script, this is by default `npm start` so make sure you have that in your `package.json` (assuming your script is called `app.js`):
```json
 "scripts": {
    "start" : "node app.js"
 }
```

3 . You also have to make changes to the port, you can't hardcode a dev-port. But you can reference herokus port without knowing it by a special variabel. So add the following to your code:
```js
const port = process.env.PORT || 4000;
```
When you upload to Heroku it will use the environment-port but when you are developing it will use the port 4000. Then reference this port in your app:
```js
app.listen(port);
```

4 . Then create a remote heroku project, kinda like creating a git repository on GitHub. This will create a project on Heroku with a random name. If you want to name your app you have to supply your own name like `heroku create project-name`. The command below will just create a random name:
```bash
heroku create
```
5 . Install the mLab MongoDB Add-on
Run the below command to install the mLab MongoDB add-on to the new Heroku app, this is a cloud-hosted MongoDB service that provides the MongoDB database used by the Node.js API.

```bash
heroku addons:create mongolab:sandbox
```
It installs the add-on with the "Sandbox" plan which is free, for more information about the MongoDB add-on and other plans see the add-on [details page](https://elements.heroku.com/addons/mongolab) on the Heroku website.


6 . Install nodejs build pack

```bash
heroku create --buildpack https://github.com/heroku/heroku-buildpack-nodejs.git
```

7 . Push your app to __Heroku__ like pushing to GitHub expect for `origin` you have `heroku` (you will see a wall of code).
```bash
git push heroku master
```

8 . Visit your newly create app by opening it via heroku:
```bash
heroku open
```


If you are getting errors you can view the error logs by running this command:
```bash
heroku logs --tail
```

This might give you a hint on what's wrong.

### Accessing MongoDB from admin UI

```bash
heroku addons:open mongolab
```
---