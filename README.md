## k8-clusters-on-vm
Lightweight Kubernetes cluster running inside a VirtualBox VM.

### Requirements
- Uses less RAM (2GB vs 4GB)
- Closer to real Kubernetes
- Multi-node clusters easily
- Perfect for VM environments

### Method
- Create the vagrant file for infrastructure setup
- Create the setup-k3d.sh
- Create the app-deployment.yaml and the webapp-ingress.yaml
- 

### How to run it
- chmod +x setup-k3d.sh​
- start vagrant: vagrant up
- enter vagrant: vagrant ssh
- deploy the webapp: 'kubectl apply -f app-deployment.yaml'
- deploy the ingress configuration: 'kubectl apply -f webapp-ingress.yaml'
- visit the web page on: localhost:8080

- NB: To ensure the yaml is in the right format, visit https://jsontotable.io/yaml-fixer

### Results

-----------------------
![alt text](image.png)

-----------------------
![alt text](image-1.png)

-----------------------
![alt text](image-2.png)

### Break Things on Purpose
- Scale your deployment to zero: kubectl scale deployment webapp --replicas=0

-------------------------------
![alt text](image-3.png)

![alt text](image-4.png)

-------------------------------

- Delete a running pod manually: kubectl delete pod <pod-name>

![alt text](image-5.png)

------------------------------
- Drain a node: 'kubectl drain <node-name> --ignore-daemonsets'
![alt text](image-6.png)
kubectl drain shows the self-healing ability of k8s