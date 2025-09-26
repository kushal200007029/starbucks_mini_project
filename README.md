# starbucks_mini_project


Starbucks mini Project

created a EC2 machine mini project & image & CI/CD piepline 
ubuntu large

enable 3000 & 8080 port 

install jenkin's

vi jenkins.sh

#!/bin/bash
sudo apt update -y
wget -O - https://packages.adoptium.net/artifactory/api/gpg/key/public | sudo tee /etc/apt/keyrings/adoptium.asc
echo "deb [signed-by=/etc/apt/keyrings/adoptium.asc] https://packages.adoptium.net/artifactory/deb $(awk -F= '/^VERSION_CODENAME/{print$2}' /etc/os-release) main" | sudo tee /etc/apt/sources.list.d/adoptium.list
sudo apt update -y
sudo apt install temurin-17-jdk -y
/usr/bin/java --version
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee /usr/share/keyrings/jenkins-keyring.asc > /dev/null
echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/ | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt-get update -y
sudo apt-get install jenkins -y
sudo systemctl start jenkins


---------------


install Docker 

vi docker.sh

sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
sudo usermod -aG docker ubuntu
sudo chmod 777 /var/run/docker.sock
newgrp docker



Check the status  


sudo systemctl status docker

------------------------

installiing 8 plugin's 

Eclipse Temurin Installer,
 NodeJS
, Docker,
 Docker Commons
, Docker Pipeline,
 Docker API,
 docker-build-step,
 Pipeline stage view 


------------------
Restart jenkin's 

------------

set credentil's 

go to this location and add the credential's

manage/credentials/store/system/domain/_/

---------

go to jenkin's Tool's add this 3 tool's 

add jdk17
node16
docker



----------------

create a pipeline


pipeline {
    agent any
    tools {
        jdk 'jdk17'
        nodejs 'node16'
    }
    stages {
        stage ("Clean Workspace") {
            steps {
                cleanWs()
            }
        }
        stage ("Git Checkout") {
            steps {
                git branch: 'main', url: 'https://github.com/Ayushmansen500/starbucks.git'
            }
        }
        stage("Install NPM Dependencies") {
            steps {
                sh "npm install"
            }
        }
        stage("Build Docker Image") {
            steps {
                sh "docker build -t starbucks ."
            }
        }
        stage("Tag & Push to DockerHub") {
            steps {
                script {
                    withDockerRegistry(credentialsId: 'docker') {
                        sh "docker tag starbucks vikas4cloud/starbucks:latest"
                        sh "docker push vikas4cloud/starbucks:latest"
                    }
                }
            }
        }
        stage("Deploy to Container") {
            steps {
                sh "docker run -d --name starbucks -p 3000:3000 vikas4cloud/starbucks:latest"
            }
        }
    }
}



-------

Change the Docker hub name 3 times with vikas4cloud  (your's) Docker hub


if u wish to deploy remote machine then 
Create a remote machine 
install docker 
&


docker run -d --name starbucks -p 3000:3000 vikas4cloud/starbucks:latest
