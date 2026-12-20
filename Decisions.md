Here I am going to walk through my thought process when going through this assignment

1. First I tried to understand this repository: 
There is a Dockerfile that copies all of the entrypoints scrips and the src code folder as well as the dependencies from the pyproject.toml file and the uv lock file, sets the default executable to docker-entrypoint.sh and sets the default argument to start as "api". depending on the argument - it will run api.sh or celery.sh. api.sh runs the fastAPI server using unicorn - run from the src folder apparently.

Given I am to make a helm chart alone I need to make deployments for both celery as well as the fast api server so there should be an environment variable that passes in the right argument: api or celery. However, I'm not sure how to override a default Dockerfile cmd off the top of my head. 

According to stack overflow in the deployment - you can pass an args argument to the container - okay so the helm chart's values file can plug this in. 

Digging into the code - tasks is something that just increments the page views and adds the total using a celery app in worker- and then clears the redis cache. the apply_async() must be from the celery wrapper - ok digging in - that merely uses a provided queue to schedule it. If the queue (increment and aggregate in this case) is not defined when the celery app is created, it will create it the first time these functions are run.  

Not entirely sure about what all the configuration regarding the celery app represents but it seems to be a worker that is taking tasks off of a queue and handling them. So the api - takes tasks and puts them on a queue - and the worker takes the tasks and does them? I don't see anything about actually doing the tasks though - that seems to happen in tasks.py - once they are annotated with @celery.app hmm okay. I have to read the celery documentation but for configuration, the two deployments should be able to talk to each other. I have to do some reading into the celery documentation to find out how they actually communicate. Ok it seems that the celery worker is reading from the queues that are passed in or created and these queues are going through RabbitMQ, that is how they communicate with each other. Redis and Postgres are used for the tasks themselves.



PROCESS
2. Setting up the environment: 
    Make provision initially failed because minikube was not installed. I installed the minikube binary for x86_64, however this was not working initially because the gcompat dynamic linker was not installed, so I installed this. And then I had to set the docker daemon as the default driver, as well as start the docker daemon. To do this, I had to add a new group for Docker and add the shell's current user to this group, which required the installaiton of the shadow-login package to use newgrp on Alpine (the OS of this codespace). However, I simply could not find out how to start the docker daemon. I eventually realized that I was in a recovery container, so i tried to restart the container - but it did not help - there was a configuration error in isntalling golang packages. So I did some research and upgraded the base image of the devcontainer to bookworm from bullseye and this seemed to finally get it working. 

2. After doing this - I created the Helm chart by hand (as opposed to using a command like Helm create). I did this because initially, all I saw the need for was the standard Chart.yaml file, the values.yaml file, and the templates. 

Within the templates I created a deployment and a service yaml file for both the api and the Celery worker, and in values, I added fields for the needed command line arguments to pass to the image, and the "DB_URI" and "REDIS_URI" for accessing redis and postgres, which I filled in with redis://<service-name>:<port> and postgresql://<service-name>:<port> because according to the documentation for the create_engine() and Redis.from_url() functions, the argument given should be a typical db and redis url, and within a Kubernetes cluster - these will search the service name in CoreDNS to find the ip address for the ports. 

I chose not to define the queue names in values.yaml, because unlike the db urls, these are highly specific to the app and celery processes, (as in it's unlikely that any other processes within the helm chart - should this expand in the future - will use them) and can simply be defined in the deployment.yaml templates. 

In the deployment files for celery and api - i added the corresponding arguments and env variables, and the correct ports

3. After linting and fixing syntax errors, I installed the helm chart using helm install ./helm. I then built the image with docker build -t celery_api_image:1.0.0 and then loaded the image into minikube's vm via minikube image load celery_api_image:1.0.0 and made sure the imagePullPolicy: is never as we are deploying a locally built image so that the pods would start. I did some additional debugging related to the psychopg v3 vs psychopg2 dependency for sqlalchemy, as I got an error with psychopg2, and research showed that the url should be postgresql+psycopg if using psygopg version 3 - which is the version defined in pyproject.toml. After this the helm chart deployed with no pods having errors. I did not initially make the services load balancers as from past work experience I usually make services NodePort by default and only change them to load balancer for testing. 

4. I deleted the celery-service realizing it wasn't needed - i created it to accompany the deployment by default, but the celery worker doesn't need to be reached from the outside, it only needs to communicate with the queues created by rabbitMQ and the redis and postgres instances to complete the tasks. I then realized that the celery worker wasn't reaching rabbit mq, so i added a line in the source code to explicity define a broker url, and added corresponding variables in the deployment and values in values.yaml. A major security risk is storing the password in plain text, I am only putting it here for the sake of the assignment. In practice - the password should be pulled from someplace like Vault or AWS Secrets manager rather than stored in plaintext in a helm chart values.yaml file. 

5. I struggled with debugging why I could not reach the api-service from outside of the cluster. I could reach it from inside by running kubectl run curl-test --rm -it --image=curlimages/curl -- sh, and then curl -v http://api-service:5000/increment, but running minikube service api-service --url and then curling that url did not work. I checked that the service was healthy, and the pods were not outputting logs from teh api request, and realized I was overcomplicating things, because kubectl has a port-forward option that I remembered from my helm chart testing days at HCL, after this, I could reach the api endpoints, and both of them worked, with no errors from the celery deployment pods. 

AI USE TRANSPARENCY: 
    I did not use AI agents like Claude, ChatGPT or Copilot to analyze the repository or write any code. I relied on documentation from Helm, Celery, and Kubernetes for syntax on defining helm chart components, passing argumetns and environment variables, and having minikube look for the image locally, as well as and adding the broker url argument as well as for setup commands to move the docker image to minikube 
    
     However prior to beginning the assignment, I had a session with Claude for a refresher on Helm chart folder structure and Kubernetes syntax, in particular for the required fields of a typical deployment or service, as well as what Celery was and how it worked. 
     
     I did prior to starting, use Google to debug what was wrong with my environment, such as why a recovery container was starting, how to rebuild, and which alpine packages to install in order to use newgrp, and what url to curl to download the minikube binary, and why I was unable to start the docker daemon, coming up with the solution to upgrade the image in the devcontainer from bullseye to bookworm. 

     

