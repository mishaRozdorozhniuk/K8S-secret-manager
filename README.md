# K8s Secret Manager

## Screenshots

### 1. Copy the app from the repository

![Copy app from repo](img/copy-py-app-from-repo-1.png)

---

### 2. Create the Dockerfile

![Dockerfile creation](img/create-appropriate-dockerfile-2.png)

---

### 3. Docker login

![Docker login](img/login-to-docker-3.png)

---

### 4. Build the Docker image

![Build docker image](img/build-docker-img-to-docker-hub-4.png)

---

### 5. Verify the built Docker image

![Check docker image](img/check-docker-image-5.png)

---

### 6. Push the Docker image to Docker Hub

![Push to Docker Hub](img/success-push-to-docker-hub-6.png)

---

### 7. Create the Deployment manifest (deployment.yaml)

![Create deployment yml](img/create-deployment-yml-8.png)

---

### 8. Create the Service manifest (service.yaml)

![Create service manifest](img/created-service-kind-7.png)

---

### 9. Apply the Deployment (kubectl apply)

```bash
kubectl apply -f deployment.yaml
```

---

### 10. Verify that pods are running

![Get pods](img/check-success-get-pods-9.png)

---

### 11. Apply the Service (kubectl apply) and verify it

![Service apply success](img/check-service-apply-success-10.png)

---

### 12. Test the Service from a temporary pod (curl)

![Run and get response](img/run-and-get-responce.png)

---
