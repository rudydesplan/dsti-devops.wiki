# Project

## Deadline

08/05/2023

## Opportunities

1. This DevOps project is based on all of the labs passed during the course.

2. Work on the project has be carried out by 2 students.


## Instructions

### 1. Web application

We Create a a Flask web application exposing REST API that uses a custom Python module, to transform a CSV file or a Dataframe from raw avocados data to prepared and accurate JSON output.

Prepared data are also stored in MongoDB Database on the cloud.

Look at the [readme.md](https://github.com/rudydesplan/dsti-devops/blob/main/flask-api/README.md) file in the flask-api directory for more information about the configuration and use

**Are proposed:**

- a little user API application
- storage in MongoDB database on cloud storage
- tests: unit, API, configuration, connection.
- health check endpoint ensuring an application is functional

### 2. CI/CD pipeline 

CI/CD (including deployment) pipeline using GitHub Actions.

2 Workflows :

Flask Api Test

![](https://github.com/rudydesplan/dsti-devops/blob/main/images/1a%20-Worfklow.jpg)
Avocado ( with build Image and Deployment on Azure)

![](https://github.com/rudydesplan/dsti-devops/blob/main/images/1b%20-Worfklow.jpg)

NB : EACH WORKFLOW HAS A README.MD AND GRAPH FILE.

### 3. Configure and provision a virtual environment and run your application using the IaC approach

1. Configure with Vagrant: 1 VM running on any Linux distribution 

Look at the [readme.md](https://github.com/rudydesplan/dsti-devops/blob/main/iac/readme.md) in the Iac Directory for instructions

We also setup a VM Machine on Azure Cloud

![](https://github.com/rudydesplan/dsti-devops/blob/main/images/2%20-VM%20Azure.jpg)

2. Provision the VM with Ansible, which includes installing and running:
  - language runtime
  - database
  - your application
  - health check of your application

Look at the [readme.md](https://github.com/rudydesplan/dsti-devops/blob/main/iac/playbooks/readme.md) in the Iac/playbooks directory

![](https://github.com/rudydesplan/dsti-devops/blob/main/images/3a.jpg)

![](https://github.com/rudydesplan/dsti-devops/blob/main/images/3b.jpg)

![](https://github.com/rudydesplan/dsti-devops/blob/main/images/3c.jpg)

### 4. Build Docker image of your application

1. Docker image of the application created via GitHubActions

![](https://github.com/rudydesplan/dsti-devops/blob/main/images/4a%20Build%20and%20Push%20Docker%20Image%20.jpg)
2. Image pushed to Azure Container Registry

![](https://github.com/rudydesplan/dsti-devops/blob/main/images/4b%20Build%20and%20Push%20Docker%20Image%20.jpg)
### 5. Make container orchestration using Docker Compose

Branch : `compose_on_k8s`

[docker-compose.yml](https://github.com/rudydesplan/dsti-devops/blob/deploy/compose_on_k8s/docker-compose.yml): file for the Avocado API running on Kubernetes, using MongoDB as its database.

Look at the [docker-compose_readme.md](https://github.com/rudydesplan/dsti-devops/blob/deploy/compose_on_k8s/docker-compose_readme.md) in the Iac/flask-api directory for more information.

Graph of the docker-compose file : [docker-compose.svg](https://github.com/rudydesplan/dsti-devops/blob/deploy/compose_on_k8s/docker-compose.svg)

On this branch we convert the Docker Compose to Kubernetes resources to deploy the application on a Azure Kubernetes Service.

![](https://github.com/rudydesplan/dsti-devops/blob/main/images/5a.jpg)
![](https://github.com/rudydesplan/dsti-devops/blob/main/images/5b.jpg)
### 6. Make docker orchestration using Kubernetes

Branch : `main`

[avocado-api.yaml](https://github.com/rudydesplan/dsti-devops/blob/main/k8s/avocado-api.yaml) Kubernetes Manifest YAML file :
  - deployments
  - services
  - namespaces

Look at the [AVOCADO-API_MANIFEST.md](https://github.com/rudydesplan/dsti-devops/blob/main/k8s/AVOCADO-API_MANIFEST.md) for more information about the manifest file.

Graphes of the manifest file present in the k8s directory. 

On this branch we use a Kubernetes Manifest YAML file to deploy the application on a Azure Kubernetes Service with Prometeus , Grafana and the possibility to also install Istio - by uncommenting lines .

The docker image is pushed to Azure Container Registry but it's also possible to push it to DockerHub - by uncommenting lines .

![](https://github.com/rudydesplan/dsti-devops/blob/main/images/6a.jpg)
![](https://github.com/rudydesplan/dsti-devops/blob/main/images/6b.jpg)

### 7. Make a service mesh using Istio

1. Deploy your application using Istio

In this project , we didn't use Istio even if it was possible but we setup the possibility to install it during the deploy phase. 

We used Azure Solution: Open Service Mesh.

![](https://github.com/rudydesplan/dsti-devops/blob/main/images/7a.jpg)

2. Create configuration:

  - route requests between 2 different versions of your app

You can route requests between two different versions of an app on a Kubernetes cluster using Azure Open Service Mesh (OSM) with Traffic Split option.

We created a TrafficSplit object to define how traffic should be split between the two versions of the application.

A TrafficSplit specifies the weights for each version of the application. In our case 50/50 .

  - traffic shifting between 2 different versions of your app

You can configure traffic shifting between two different versions of an app on a Kubernetes cluster using Azure Open Service Mesh (OSM) with Traffic Split option. In our case , we just have to update value of the weights of the backends over time.

![](https://github.com/rudydesplan/dsti-devops/blob/main/images/7b.jpg)
![](https://github.com/rudydesplan/dsti-devops/blob/main/images/7c.jpg)
  
### 8. Implement Monitoring to your containerized application

1. Install Prometheus and Grafana to your K8s cluster

It was done in the deployment phase of the workflow

![](https://github.com/rudydesplan/dsti-devops/blob/main/images/8a.jpg)
![](https://github.com/rudydesplan/dsti-devops/blob/main/images/8b.jpg)
![](https://github.com/rudydesplan/dsti-devops/blob/main/images/8c.jpg)
![](https://github.com/rudydesplan/dsti-devops/blob/main/images/8d.jpg)

2. Set up monitoring with Prometheus:

  - Prometheus should contact the application (eg. health check endpoint) and pull its status
  - You should be able to see the status of the application on Prometheus

  WE DIDN'T COMPLETE THIS PART OF THE EXERCICE because we didn't expose endpoints as Prometheus metrics but to
  make Prometheus contact our application's health check endpoint and pull its status, we needed to expose the health check status as a Prometheus metric in our application and configure Prometheus to scrape that metric.

![](https://github.com/rudydesplan/dsti-devops/blob/main/images/8e.png)
![](https://github.com/rudydesplan/dsti-devops/blob/main/images/8f.png)

3. Set up monitoring with Grafana:

  - Link it to the Prometheus server and display the monitored applications

  We linked Graphana to Prometheus server and also Azure Monitor ( so we had 2 Data Sources)

  We also setup a Graphana Cloud Monitoring ( for that it was also necessary to expose Prometheus servia via a Load Balancer)

![](https://github.com/rudydesplan/dsti-devops/blob/main/images/8g.jpg)
![](https://github.com/rudydesplan/dsti-devops/blob/main/images/8h.jpg)
![](https://github.com/rudydesplan/dsti-devops/blob/main/images/8i.jpg)
![](https://github.com/rudydesplan/dsti-devops/blob/main/images/8j.jpg)
![](https://github.com/rudydesplan/dsti-devops/blob/main/images/8k-1.jpg)
![](https://github.com/rudydesplan/dsti-devops/blob/main/images/8k-2.jpg)
![](https://github.com/rudydesplan/dsti-devops/blob/main/images/8l-1.jpg)
![](https://github.com/rudydesplan/dsti-devops/blob/main/images/8l-2.jpg)

  - Create alerts and trigger them by shutting down your applications.

  We created a NoData Alert which was triggered by stopping the application .

![](https://github.com/rudydesplan/dsti-devops/blob/main/images/8m.jpg)
![](https://github.com/rudydesplan/dsti-devops/blob/main/images/8n.jpg)
![](https://github.com/rudydesplan/dsti-devops/blob/main/images/8o.jpg)
![](https://github.com/rudydesplan/dsti-devops/blob/main/images/8p.jpg)

### Nexus Pypi Proxy  Reposiroty ( BONUS TASK )
The proxy repository for PyPI packages provides a cache of files available on the index making access to components from the Python Package Index more reliable. 

We set up a Nexus PyPI proxy repository to access a remote package index . 
For that we decided to importe Nexus3 docker image and run Nexus 3 on a Container Instance Linked to a Volume Storage on Azure.

![](https://github.com/rudydesplan/dsti-devops/blob/main/images/9a.jpg)
![](https://github.com/rudydesplan/dsti-devops/blob/main/images/9b.jpg)
![](https://github.com/rudydesplan/dsti-devops/blob/main/images/9c.jpg)
![](https://github.com/rudydesplan/dsti-devops/blob/main/images/9d.jpg)

## Structure

Here is an example structure of oour project repository:

```
.github/
flask-api/
  src/
  test/
  conf/
  CHANGELOG.md
  package.json
  Dockerfile
iac/
  Vagrantfile
  playbooks/
images/
k8s/
labs/
mongo-init-scripts/
.gitignore
.env
.whitesource
README.md
DOCKER-COMPOSE_README.md
docker-compose.svg
docker-compose.yml
requirements.txt
...
```