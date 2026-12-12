\# MongoDB and Mongo Express Deployment on Kubernetes (Minikube)



\## Project Overview



This project demonstrates deploying a MongoDB database and Mongo Express web-based administration interface on a local Kubernetes cluster using Minikube.



The application uses Kubernetes Deployments, Services, Secrets, and ConfigMaps to manage application deployment, networking, and configuration.



\## Architecture



```text

&#x20;                Browser

&#x20;                   |

&#x20;                   |

&#x20;         Mongo Express UI

&#x20;             Port 8081

&#x20;                   |

&#x20;         mongo-express-service

&#x20;            NodePort 30000

&#x20;                   |

&#x20;         Mongo Express Pod

&#x20;                   |

&#x20;            mongodb-service

&#x20;              Port 27017

&#x20;                   |

&#x20;             MongoDB Pod

&#x20;                   |

&#x20;                Database

```



\## Technologies Used



\- Kubernetes

\- Minikube

\- Docker

\- MongoDB

\- Mongo Express

\- YAML

\- kubectl

\- Git and GitHub



\## Project Structure



```text

mongodb-mongoexpress-k8s/

│

├── README.md

├── mongo-secret.yaml

├── mongo-configmap.yaml

├── mongo.yaml

├── mongo-express.yaml

│

└── screenshots/

&#x20;   ├── home.png

&#x20;   ├── dashboard.png

&#x20;   └── user.png

```



\## Kubernetes Components Explained



\### 1. Secret



File: `mongo-secret.yaml`



Stores MongoDB administrator credentials.



Kubernetes Secret keeps sensitive configuration separate from application deployment manifests.



\*\*Note:\*\* Kubernetes Secret values in this project are Base64-encoded, not encrypted by default. These are demonstration credentials only and must not be reused in production.



\### 2. ConfigMap



File: `mongo-configmap.yaml`



Stores the MongoDB Service hostname used by Mongo Express.



```yaml

data:

&#x20; database\_url: mongodb-service

```



The ConfigMap allows us to separate non-sensitive application configuration from deployment specifications.



\### 3. MongoDB Deployment and Service



File: `mongo.yaml`



\- Deploys the MongoDB container.

\- Uses the MongoDB Docker image.

\- Runs one replica.

\- Exposes container port 27017.

\- Retrieves administrator credentials from the Kubernetes Secret.

\- Creates an internal ClusterIP Service named `mongodb-service`.



\### 4. Mongo Express Deployment and Service



File: `mongo-express.yaml`



\- Deploys the Mongo Express container.

\- Runs one replica.

\- Uses the Mongo Express Docker image.

\- Retrieves MongoDB credentials from the Secret.

\- Retrieves the MongoDB Service hostname from the ConfigMap.

\- Exposes the web interface on port 8081.

\- Uses a LoadBalancer-type Service with NodePort 30000 for external access through Minikube.



\## Project Screenshots



\### 1. Mongo Express Home Page



!\[Mongo Express Home Page](screenshots/home.png)



\### 2. Mongo Express Dashboard



!\[Mongo Express Dashboard](screenshots/dashboard.png)



\### 3. MongoDB User Document



!\[MongoDB User Document](screenshots/user.png)



These screenshots demonstrate the running Mongo Express interface, database access, and inserted MongoDB document.



\## Prerequisites



Install the following tools:



\- Docker Desktop

\- Minikube

\- kubectl

\- Git



Verify installations:



```bash

docker --version

minikube version

kubectl version --client

git --version

```



\## Deployment Steps



\### Step 1: Start Minikube



```bash

minikube start --driver=docker

```



This starts a local Kubernetes cluster using Docker as the driver.



Verify the cluster:



```bash

kubectl cluster-info

kubectl get nodes

```



\### Step 2: Apply MongoDB Secret



```bash

kubectl apply -f mongo-secret.yaml

```



Verify:



```bash

kubectl get secrets

kubectl describe secret mongodb-secret

```



\### Step 3: Apply ConfigMap



```bash

kubectl apply -f mongo-configmap.yaml

```



Verify:



```bash

kubectl get configmaps

kubectl describe configmap mongodb-configmap

```



\### Step 4: Deploy MongoDB



```bash

kubectl apply -f mongo.yaml

```



Verify:



```bash

kubectl get deployments

kubectl get pods

kubectl get services

```



\### Step 5: Deploy Mongo Express



```bash

kubectl apply -f mongo-express.yaml

```



Verify:



```bash

kubectl get deployments

kubectl get pods

kubectl get services

```



\### Step 6: Access Mongo Express



```bash

minikube service mongo-express-service

```



This opens the Mongo Express dashboard in your browser.



The service uses port 30000 as its NodePort.



\## Verify MongoDB Connectivity



Execute the following command:



```bash

kubectl exec deployment/mongodb-deployment -- mongosh -u username -p password --authenticationDatabase admin --eval "db.runCommand({ping:1})"

```



Expected result:



```text

{ ok: 1 }

```



This verifies that MongoDB is running and accepting authenticated connections.



\## MongoDB Operations



Connect to MongoDB:



```bash

kubectl exec -it deployment/mongodb-deployment -- mongosh -u username -p password --authenticationDatabase admin

```



Create a database:



```javascript

use devops-demo

```



Create a collection:



```javascript

db.createCollection("employees")

```



Insert a document:



```javascript

db.employees.insertOne({

&#x20; name: "Ritesh",

&#x20; role: "Cloud and Infrastructure Engineer",

&#x20; skills: \["Linux", "Kubernetes", "Docker"],

&#x20; platform: "Minikube"

})

```



Display records:



```javascript

db.employees.find().pretty()

```



Count documents:



```javascript

db.employees.countDocuments()

```



\## Useful Kubernetes Commands



| Command | Purpose |

|---|---|

| `kubectl get pods` | List pods |

| `kubectl get deployments` | List deployments |

| `kubectl get services` | List services |

| `kubectl get configmaps` | List ConfigMaps |

| `kubectl get secrets` | List Secrets |

| `kubectl describe pod <pod-name>` | Inspect pod details |

| `kubectl logs <pod-name>` | Check container logs |

| `kubectl get all` | View common Kubernetes resources |

| `kubectl delete -f <file>` | Delete resources defined in a manifest |

| `kubectl exec -it <pod-name> -- sh` | Open a shell inside a pod |



\## Troubleshooting



\### Check pod status



```bash

kubectl get pods

```



\### Check MongoDB logs



```bash

kubectl logs deployment/mongodb-deployment

```



\### Check Mongo Express logs



```bash

kubectl logs deployment/mongo-express

```



\### Describe a pod



```bash

kubectl describe pod <pod-name>

```



\### Check service configuration



```bash

kubectl get svc

```



\### Common Issues



\- \*\*ImagePullBackOff:\*\* Check image name, tag and Docker image availability.

\- \*\*CrashLoopBackOff:\*\* Check container logs and environment variables.

\- \*\*MongoDB connection failure:\*\* Verify the MongoDB Service name, port, credentials and ConfigMap.

\- \*\*Service not accessible:\*\* Verify the Service type, NodePort and Minikube status.



\## Important Concepts Learned



\- Kubernetes Deployments and Pods.

\- Kubernetes Services: ClusterIP and LoadBalancer/NodePort access.

\- Kubernetes Secrets and ConfigMaps.

\- Internal service discovery using Kubernetes DNS.

\- Containerized application deployment.

\- MongoDB authentication.

\- Application-to-database connectivity.

\- Using kubectl to troubleshoot Kubernetes resources.



\## Limitations and Future Improvements



\- Configure PersistentVolume and PersistentVolumeClaim for MongoDB data persistence.

\- Use stronger credential management and encryption for production deployments.

\- Add readiness and liveness probes.

\- Configure resource requests and limits.

\- Implement monitoring using Prometheus and Grafana.

\- Explore Helm charts for application deployment.



\*\*Current limitation:\*\* This project does not configure a PersistentVolume or PersistentVolumeClaim for MongoDB. Database persistence across pod replacement is therefore not guaranteed.



\## Author



\*\*Ritesh Yadav\*\*



Cloud and Infrastructure Engineer



GitHub: https://github.com/riteshyadav27

