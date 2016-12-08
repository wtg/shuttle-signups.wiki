## Development and Deployment
**This project is developed on the MEAN stack (MongoDB, Express.js, Angular.js, and Node.js).**

Before you begin, you should make sure that you have both MongoDB and Node.js installed on your system. If you don't, you can find information about installing each [here](https://docs.mongodb.com/v3.2/installation/) and [here](https://nodejs.org/en/download/package-manager/), respectively.
Eventually, we want to look into installing MongoDB using [npm](https://www.npmjs.com/) automatically when you run ```npm install``` below.

Next, you're going to want to clone this repository (if you haven't done so already), and ```cd``` into it. Run ```npm install```, sit back and relax. This project has many dependencies that need to download.

Great! Now, we're ready to run the application. Make sure MongoDB is already running, and simply run ```npm start```. By default, the application runs on port 8080, but this can easily be changed using an environment variable.

In the future, we'll provide an init script that will allow running Shuttle Signups as a service on Linux distributions (which grants you tons of amenities, such as automatically running on start-up). For now, you can look into using [```forever```](https://www.npmjs.com/package/forever).