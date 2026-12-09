# Enterprise CI/CD & GitOps Platform

Welcome to **Enterprise CI/CD & GitOps Platform**!

Are you looking to learn Jenkins from scratch, starting with installation and progressing towards building end-to-end CI/CD pipelines? Then you're in the right place!

This repository contains hands-on DevOps projects covering Jenkins, Docker, Kubernetes, Maven, SonarQube, Argo CD, Helm, and much more.

## Installation on EC2 Instance

YouTube Video:

https://www.youtube.com/watch?v=zZfhAXfBvVA&list=RDCMUCnnQ3ybuyFdzvgv2Ky5jnAA&index=1

![Screenshot 2023-02-01 at 5 46 14 PM](https://user-images.githubusercontent.com/43399466/216040281-6c8b89c3-8c22-4620-ad1c-8edd78eb31ae.png)

Install Jenkins, configure Docker as an agent, set up CI/CD pipelines, deploy applications to Kubernetes, and much more.

## AWS EC2 Instance

- Go to the AWS Console.
- Navigate to Instances.
- Click on Launch Instances.

<img width="994" alt="Screenshot 2023-02-01 at 12 37 45 PM" src="https://user-images.githubusercontent.com/43399466/215974891-196abfe9-ace0-407b-abd2-adcffe218e3f.png">

### Install Jenkins

**Prerequisite:**
- Java (JDK)

### Run the following commands to install Java and Jenkins.

**Install Java**

```bash
sudo apt update
sudo apt install openjdk-17-jre
```

**Verify that Java is installed:**

```bash
java -version
```

Now, proceed with installing Jenkins.

```bash
curl -fsSL https://pkg.jenkins.io/debian/jenkins.io-2023.key | sudo tee \
  /usr/share/keyrings/jenkins-keyring.asc > /dev/null
echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt-get update
sudo apt-get install jenkins
```

**Note:** By default, Jenkins will not be accessible externally because AWS Security Groups restrict inbound traffic. Add an inbound rule for TCP port `8080`, allowing access only from your trusted IP address.

- EC2 > Instances > Click on the Instance ID.
- In the bottom tabs, click on Security.
- Navigate to Security Groups.
- Edit inbound rules and add the required TCP port `8080` rule.

<img width="1187" alt="Screenshot 2023-02-01 at 12 42 01 PM" src="https://user-images.githubusercontent.com/43399466/215975712-2fc569cb-9d76-49b4-9345-d8b62187aa22.png">

### Log in to Jenkins using the following URL:

```text
http://<ec2-instance-public-ip-address>:8080
```

You can find the EC2 instance's public IP address on the AWS EC2 console.

**Note:** Avoid allowing `All Traffic` to your EC2 instance. Instead:

1. Remove any unnecessary inbound traffic rules.
2. Allow only the required custom TCP ports.
3. Restrict SSH (port `22`) to your trusted IP address.

After accessing Jenkins:

- Run the following command to retrieve the Jenkins administrator password:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

- Copy the password and enter it on the Jenkins setup page.

<img width="1291" alt="Screenshot 2023-02-01 at 10 56 25 AM" src="https://user-images.githubusercontent.com/43399466/215959008-3ebca431-1f14-4d81-9f12-6bb232bfbee3.png">

### Click on Install Suggested Plugins

<img width="1291" alt="Screenshot 2023-02-01 at 10 58 40 AM" src="https://user-images.githubusercontent.com/43399466/215959294-047eadef-7e64-4795-bd3b-b1efb0375988.png">

Wait for Jenkins to finish installing the suggested plugins.

<img width="1291" alt="Screenshot 2023-02-01 at 10 59 31 AM" src="https://user-images.githubusercontent.com/43399466/215959398-344b5721-28ec-47a5-8908-b698e435608d.png">

Create your first administrator user or skip this step.

If you plan to use this Jenkins instance for future projects, creating an administrator account is recommended.

<img width="990" alt="Screenshot 2023-02-01 at 11 02 09 AM" src="https://user-images.githubusercontent.com/43399466/215959757-403246c8-e739-4103-9265-6bdab418013e.png">

Jenkins installation is now complete. You can start using Jenkins!

<img width="990" alt="Screenshot 2023-02-01 at 11 14 13 AM" src="https://user-images.githubusercontent.com/43399466/215961440-3f13f82b-61a2-4117-88bc-0da265a67fa7.png">

## Install the Docker Pipeline Plugin in Jenkins

- Log in to Jenkins.
- Go to Manage Jenkins > Manage Plugins.
- In the Available tab, search for "Docker Pipeline".
- Select the plugin and click the Install button.
- Restart Jenkins after the plugin is installed.

<img width="1392" alt="Screenshot 2023-02-01 at 12 17 02 PM" src="https://user-images.githubusercontent.com/43399466/215973898-7c366525-15db-4876-bd71-49522ecb267d.png">

Wait for Jenkins to restart.

## Docker Agent Configuration

Run the following commands to install Docker.

```bash
sudo apt update
sudo apt install docker.io
```

### Grant Docker permissions to the Jenkins and Ubuntu users.

```bash
sudo su -
usermod -aG docker jenkins
usermod -aG docker ubuntu
systemctl restart docker
```

Once you have completed the above steps, it is recommended to restart Jenkins.

```text
http://<ec2-instance-public-ip>:8080/restart
```

The Docker agent configuration is now complete.

---

## Author

**Hasin Ullah**

Aspiring DevOps Engineer | CI/CD | Kubernetes | Docker | Jenkins | GitOps

GitHub: [Hasin Ullah](https://github.com/hasinUllah565)

## Repository

**Enterprise CI/CD & GitOps Platform**

This repository is part of my hands-on DevOps learning journey, where I continuously build and explore real-world automation and deployment workflows.

If you find this repository useful, consider giving it a ⭐ star!
