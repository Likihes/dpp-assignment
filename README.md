# 3tier-Application
Step 1: Install Prerequisites   
Windows: Docker Desktop
1. Download from: docker.com/products/docker-desktop
2. Run installer, enable 'Use WSL 2'
3. Restart PC
4. Verify: docker --version

5. 1.2 — Install Minikube & kubectl or kubedum
6. Windows (PowerShell as Admin)
winget install Kubernetes.minikube
winget install Kubernetes.kubectl

check the version
minikube version
kubectl version --client

1.3 — Install Java 17 
java -version

1.4 — Install Maven (for local testing)
download from: maven.apache.org
# download Download binary zip
#Extract to C:\Program Files\Maven
#Set environment variables:
#MAVEN_HOME = C:\Program Files\Maven
#Add to PATH: %MAVEN_HOME%\bin
mvn -version

1.5 — Start Minikube

minikube start --driver=docker --cpus=2 --memory=4096

kubectl get nodes
# Should show: minikube   Ready   control-plane

Deploy to Minikube & Access the A





