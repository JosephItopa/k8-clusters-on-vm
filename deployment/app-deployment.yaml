apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
        volumeMounts:
        - name: html
          mountPath: /usr/share/nginx/html
      volumes:
      - name: html
        configMap:
          name: webapp-html
---
apiVersion: v1
kind: ConfigMap
metadata:
    name: webapp-html
data:
    index.html: |
      <html>
      <head><title>k3d Lab</title></head>​
      <body style="font-family: Arial; text-align: center; padding: 50px;">​
        <h1>Running in k3d!</h1>​
        <p>Kubernetes cluster inside VirtualBox VM</p>​
        <p>Hostname: <span id="host"></span></p>​
        <script>​
            fetch('/hostname').then(r => r.text()).then(h => ​
                document.getElementById('host').textContent = h​
            );​
        </script>​
      </body>​
      </html>​
---
apiVersion: v1
kind: Service
metadata:
    name: webapp
spec:
    type: LoadBalancer
    selector: 
        app: webapp
    ports:
      - port: 80
        targetPort: 80