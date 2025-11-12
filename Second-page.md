
## 🧩 **Jenkins Pipeline Setup**

Paste this directly into your GitHub Wiki editor:

---

### ⚙️ **Objective**

This section documents how Jenkins is configured to automate the CI/CD pipeline — from code build to deployment.
It includes installation steps, pipeline configuration, and integration with GitHub and DockerHub.

---

### 🧰 **Prerequisites**

* Jenkins installed on a server (Linux/Windows)
* Git installed and configured
* Docker installed and running
* Access to GitHub repository
* DockerHub account (for image push)

---

### 🧱 **1️⃣ Jenkins Installation**

**On Ubuntu (recommended):**

```bash
sudo apt update
sudo apt install openjdk-17-jdk -y
wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -
sudo sh -c 'echo deb https://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
sudo apt update
sudo apt install jenkins -y
sudo systemctl enable jenkins
sudo systemctl start jenkins
```

Access Jenkins UI at:
👉 `http://<your-server-ip>:8080`

---

### 🧑‍💻 **2️⃣ Configure Jenkins**

1. Unlock Jenkins using the password from:

   ```bash
   sudo cat /var/lib/jenkins/secrets/initialAdminPassword
   ```
2. Install **recommended plugins**
3. Create an **admin user**
4. Set up Jenkins URL in **Manage Jenkins → Configure System**

---

### 🔐 **3️⃣ Connect GitHub**

* Go to **Manage Jenkins → Credentials → Global → Add Credentials**
  Add your **GitHub username + Personal Access Token**
* Then in your Jenkins job or pipeline, use that credential ID for `git` checkout.

---

### 🐳 **4️⃣ Connect DockerHub**

* Add DockerHub credentials under **Manage Jenkins → Credentials**
* In pipeline, use environment variables:

  ```groovy
  environment {
      DOCKERHUB_USER = credentials('dockerhub-user')
      DOCKERHUB_PASS = credentials('dockerhub-pass')
  }
  ```

---

### 📜 **5️⃣ Jenkinsfile Example**

Create a file named **`Jenkinsfile`** in your repo root:

```groovy
pipeline {
    agent any

    environment {
        DOCKERHUB_USER = credentials('dockerhub-user')
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Hirengopalka/devops-cicd-project.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $DOCKERHUB_USER/devops-cicd-app:latest .'
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([string(credentialsId: 'dockerhub-pass', variable: 'DOCKER_PASS')]) {
                    sh 'echo $DOCKER_PASS | docker login -u $DOCKERHUB_USER --password-stdin'
                    sh 'docker push $DOCKERHUB_USER/devops-cicd-app:latest'
                }
            }
        }

        stage('Deploy') {
            steps {
                sh 'ansible-playbook ansible/deploy.yml'
            }
        }
    }

    post {
        always {
            echo "Pipeline execution completed."
        }
    }
}
```

---

### 📊 **6️⃣ Verify Pipeline Run**

After pushing the Jenkinsfile:

1. Create a **new pipeline job** in Jenkins
2. Select *“Pipeline script from SCM”*
3. Choose **Git**, and add your repo URL
4. Save → Build Now

If configured correctly, Jenkins will:

* Pull code
* Build the project
* Create Docker image
* Push it to DockerHub
* Deploy via Ansible

---

### 🧠 **Pro Tips**

* Use **webhooks** in GitHub → so Jenkins builds automatically after every commit
* Store secrets in **Jenkins credentials**, not in your Jenkinsfile
* Add Slack or Email notification stage for build results


