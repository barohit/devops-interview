How to run: 
    1. Start the docker daemon with sudo dockerd. 
    2. Run make provision, this will start minikube
    3. docker build -t celery_api_image:1.0.0 . 
        This will build the docker image
    4. Move the docker image to minikube with "minikube image load celery_api_image:1.0.0"
    5. Install the helm chart with helm install celery-api-workload ./helm
    6. Check that all of the pods and services are healthy with "kubectl get pods" and "kubectl get services". No namespace argument is needed as we are using the default for this. 
    7. Setup port fowarding with kubectl port-forward svc/api-service 5000:5000
    8. Increment page counts with curl -X POST "localhost:5000/increment". This command can be run multiple times
    9. Aggregate page counts with curl -X POST "localhost:5000/aggregate"
    10. Check the logs with "kubectl logs <pod name>" for either the celery or the api pods to check for errors. 