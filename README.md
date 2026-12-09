# Automated Flask CI/CD Pipeline using GitHub Actions, Docker & AWS EC2

## Project Overview

This project implements an automated Continuous Integration and Continuous Deployment (CI/CD) pipeline for a Python Flask web application.

GitHub Actions automates Python syntax validation, Docker image building, publishing the image to Docker Hub, and deploying the application to an AWS EC2 instance through SSH.

The project demonstrates an end-to-end containerized deployment workflow using cloud infrastructure and automation tools.

## Architecture

WSL Developer Environment → GitHub Repository → GitHub Actions → Docker Hub → AWS EC2 → Flask Application

See the architecture diagram in the `screenshots/` directory.

## Features

- Automated CI/CD pipeline triggered by pushes to the `main` branch
- Python dependency installation and syntax validation
- Docker image build and push to Docker Hub
- SSH-based automated deployment to AWS EC2
- Docker container replacement during deployment
- Flask application accessible through EC2 public IP
- GitHub Actions Secrets for sensitive deployment credentials

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.12 | Application development |
| Flask | Web application framework |
| Docker | Application containerization |
| Git & GitHub | Version control and source code hosting |
| GitHub Actions | CI/CD automation |
| Docker Hub | Container image registry |
| AWS EC2 | Application hosting |
| AWS Security Groups | Network access control |
| SSH | Secure deployment connection |
| WSL Ubuntu | Local development environment |

## CI/CD Workflow

1. Developer modifies the Flask application in WSL.
2. Changes are pushed to the GitHub `main` branch.
3. GitHub Actions checks out the source code.
4. Python dependencies are installed.
5. Python syntax is validated using `compileall`.
6. Docker authenticates with Docker Hub.
7. The Docker image is built and pushed to Docker Hub.
8. GitHub Actions connects to EC2 using SSH.
9. EC2 pulls the latest Docker image.
10. The previous deployment container is replaced.
11. The Flask application runs on EC2 port `5002`.

## Docker Image

Docker Hub repository:

https://hub.docker.com/r/kalyanaramansri/flask-github-actions

Image:

`kalyanaramansri/flask-github-actions:latest`

## Application Deployment

The application is deployed to an AWS EC2 Ubuntu instance using Docker.

The deployment container uses the following port mapping:

`5002:5000`

- EC2 host port: `5002`
- Container port: `5000`

Application URL:

`http://<EC2-PUBLIC-IP>:5002`

The EC2 Security Group must allow inbound TCP traffic on port `5002` for external access.

## GitHub Actions Secrets

The workflow uses repository secrets for deployment authentication:

- `EC2_HOST`
- `EC2_USER`
- `EC2_SSH_PRIVATE_KEY`
- `EC2_SSH_PASSPHRASE`
- `DOCKER_PASSWORD`

The Docker Hub username is configured using the repository variable `DOCKER_USERNAME`.

Sensitive credentials must never be committed to the repository.

## Project Structure

```text
Automated-Flask-CI-CD/
├── app.py
├── Dockerfile
├── requirements.txt
├── README.md
├── templates/
│   └── index.html
├── screenshots/
└── .github/
    └── workflows/
        └── ci-cd.yml
```

## Troubleshooting

### Application is not accessible externally

- Verify that the Docker container is running.
- Check container logs using `docker logs`.
- Test the application locally on EC2 using `curl localhost:5002`.
- Verify that the EC2 Security Group allows inbound TCP port `5002`.

### SSH deployment authentication failure

- Verify that the private key is correctly configured in GitHub Actions Secrets.
- Verify the SSH key passphrase secret.
- Confirm that the corresponding public key is authorized on EC2.

### Docker container deployment failure

- Check the Docker container status.
- Review Docker logs.
- Verify the image name and port mapping.

## Learning Outcomes

- Implemented an end-to-end CI/CD pipeline.
- Practiced Docker image creation and container lifecycle management.
- Integrated GitHub Actions with Docker Hub.
- Automated application deployment to AWS EC2.
- Configured SSH authentication and AWS Security Groups.
- Troubleshot deployment and network connectivity issues.

## Future Enhancements

- Add automated application tests.
- Use versioned Docker image tags instead of only `latest`.
- Implement deployment health checks.
- Introduce rollback capabilities.
- Add application monitoring using AWS CloudWatch.

## Author

Kalyanaraman S

GitHub: https://github.com/Kalyanaramansri

LinkedIn: https://www.linkedin.com/in/kalyanaramansri-cloud
