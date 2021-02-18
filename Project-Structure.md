Here is the basic layout of the project:
```
├── Dockerfile 			// Contains information for Docker builds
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