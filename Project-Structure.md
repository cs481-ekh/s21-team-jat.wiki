Here is the basic layout of the project:
```
├── Dockerfile 			// Build script for Docker
├── README.md
├── app.js 			// Main logic for the Node server
├── bin 			// Executable for the server
│   └── www
├── build.sh 			// Build script
├── clean.sh 			// Clean script
├── ecosystem.config.js 	// Configuration for the process runner (PM2)
├── package-lock.json 		// List of dependencies
├── package.json 		// Contains build and run scripts
├── public 			// Contains static images/JS/CSS
│   ├── images
│   ├── javascripts
│   └── stylesheets
├── python 			// Contains Python scripts
│   └── ...
├── routes 			// Routing logic
│   └── ...
├── test 			// JS unit testing
│   └── ...
├── test.sh 			// Test script
├── test_files 			// Contains output files used for development
│   └── ...
├── users.json 			// JSON-formatted list of authorized users
└── views 			// EJS views
    └── ...
```

The main logic of the server application is found in app.js. Server routing is defined in `routes/`. The routing logic of `localhost:3000/users` for example is found in `routes/users.js`. Much of the structure is standard Express boilerplate generated with [express-generator](https://www.npmjs.com/package/express-generator). 

Python scripts, including unit tests, are located in `python/`. Sample Python input files are located in `test_files/`.

NodeJS tests are executed via [Mocha](https://mochajs.org/) and are located in `test/`.