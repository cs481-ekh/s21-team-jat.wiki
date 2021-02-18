## Docker Hub
To run the application with Docker on port 3000, run the following from the command line (PowerShell, Bash, etc.):
```
docker run -d -p 3000:3000 aidanvanleuven/ald-monitor:latest --name ald-monitor
```

Docker will download the image and run it in the background. To see log information, use:
```
docker logs ald-monitor
```

To stop the Docker container, use:
```
docker stop ald-monitor
```

## Source
Clone the repository and run:
```
docker build -t aidanvanleuven/ald-monitor:latest .
```

And then:
```
docker run -d -p 3000:3000 aidanvanleuven/ald-monitor:latest --name ald-monitor
```