Dockerized App Deployment using GitHub Actions & AWS EC2

1) Project Overview :

I built this project mainly to practice Docker deployment and understand how automatic deployment works using GitHub Actions and AWS EC2.

For testing the deployment workflow, I used a basic Flask application and deployed it inside a Docker container on an AWS EC2 Ubuntu server.

Whenever new changes are pushed to the GitHub repository, the GitHub Actions workflow automatically updates the application running on the EC2 server.

Live Application URL:

http://13.222.130.122:5000


2) Technologies Used :

a) Python  
b) Flask  
c) Docker  
d) GitHub Actions  
e) AWS EC2  
f) Ubuntu Linux  
g) Git

3) Local Setup Instructions :

1) Clone Repository

Clone the project using the command below:

git clone "https://github.com/Sanjeevi-VP/dockerized-app-deployment.git"

2) Open Project Folder

cd dockerized-app-deployment

3) Build Docker Image

docker build -t flask-app .

4) Run Docker Container

Start the Docker container using:

docker run -d -p 5000:5000 --name my-flask-app flask-app

5) Open Browser

http://localhost:5000


4) GitHub Actions CI/CD Workflow :

Whenever code is pushed to the main branch:

a) GitHub Actions workflow starts  
b) Connects to AWS EC2 using SSH  
c) Pulls latest code from GitHub  
d) Builds Docker image  
e) Runs updated container automatically

GitHub Secrets used:

a) EC2_HOST  
b) EC2_USER  
c) EC2_SSH_KEY

Workflow file:

.github/workflows/deploy.yml


5) Challenges & Learnings :

Some things I learned during this project:

a) Docker container setup  
b) AWS EC2 deployment  
c) SSH connection setup  
d) GitHub Actions workflow basics  
e) Basic CI/CD automation

Some issues I faced:

a) Docker virtualization setup  
b) EC2 security group configuration  
c) SSH authentication issues  
d) Docker permission errors


6) Future Improvements :

a) Add custom domain  
b) Add HTTPS setup  
c) Improve frontend UI
