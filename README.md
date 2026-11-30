# Industrial IoT Device Monitoring Dashboard

## Project title and description

The Device monitoring dashboard is a web application that monitors temperature, humidity and pressure of multiple devices in a manufacturing plant. This dashboard can help the user to monitor multiple devices or machines planted in various location remotely. It also provides historical data of machine for analysis and can control the device whether to be kept online or offline in crucial cases.

## Tech stack

# Category				Technologies

Programming Language	Python

Web Framework			Flask

Frontend				HTML, CSS, JavaScript, Bootstrap

Version Control			Git, GitHub

CI/CD					Jenkins

Automation				GitHub Webhooks

Containerization		Docker, DockerHub

Cloud Platform			AWS EC2

Storage / Backup		AWS S3

Monitoring				Prometheus

Visualization			Grafana

Operating System		Ubuntu Linux

Testing					Pytest

## Setup and run locally

### Prerequisites

- Python 3.12 or newer
- pip
- AWS credentials and access to the configured S3 bucket if you want to store sensor readings or view historical data
- Docker (optional, for running the container)

## Step 1: Clone the Repository

git clone https://github.com/Jovisha509/Capstone_Project.git

cd Capstone_Project

## Step 2: Create a Python Virtual Environment

python3 -m venv .venv

Activate the environment:

source .venv/bin/activate

## Step 3: Install Dependencies

pip install --upgrade pip

pip install -r requirements.txt

## Step 4: Run the Application Locally

python3 app.py

# Open the browser and access:

http://40.192.37.110:5000

## Step 5: Run Application Tests

pytest tests/

## Step 6: Build the Docker Image

docker build -t iot-dashboard .

## Step 7: Run the Docker Container

docker run -d \
  --name iot-dashboard \
  -p 5000:5000 \

# Access the application:

http://localhost:5000

To verify the running container:

docker ps

To view application logs:

docker logs iot-dashboard

## CI/CD flow

The `Jenkinsfile` defines these pipeline stages:

1. **Checkout:** Clones the `main` branch from this GitHub repository.
2. **Test:** Creates a Python virtual environment, installs project dependencies, and runs `pytest tests/`.
3. **Build Docker Image:** Builds the application image and tags it as `jovishajv/capstone_proj_repo:latest`.
4. **Push to Docker Hub:** Logs in with the Jenkins credential `dochub-token` and pushes the image.
5. **Deploy:** Pulls the image, replaces the existing `capstone_proj_repo` container, and starts the new container with port 5000 published.

