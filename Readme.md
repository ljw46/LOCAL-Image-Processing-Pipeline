Image Processing Pipeline (Local Filesystem Development)

This project demonstrates a decoupled, event-driven image processing pipeline using FastAPI (Producer), Redpanda (Message Broker), and Python Workers (Consumer/Processor).

For local development, files are saved directly to the local disk (static/images) and we use Docker Compose to manage the Redpanda infrastructure service.

This follows the tutorial found here https://www.redpanda.com/blog/asynchronous-request-reply-pattern-python-kafka


![Alt Text](design.jpg "Design")

🚀 Prerequisites

You must have the following software installed on your machine:

    Docker & Docker Compose

    Python 3.9+ (or compatible)

🛠️ Project Setup

1. Python Virtual Environments

Set up virtual environments and install dependencies for both Python services. Note that for this local version, google-cloud-storage should not be in your requirements.txt.

# Setup the Virtual Python environment

python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

Note you may need to install the python venv package first - apt install python3.12-venv


⚙️ Running Infrastructure (Docker Compose)

The docker-compose.yaml should now only include the Redpanda broker and the optional Console UI.

    Start Services: Run this command from the directory containing docker-compose.yaml:

    docker compose up -d

    Verify Access:

        Redpanda Console: Access the UI at http://localhost:8080 (wait 30-60 seconds for Redpanda to become fully healthy).

🏃 Running the Application Services

You must run each Python service in a separate terminal.

1. Run the Image Processor (Consumer)

This service listens for messages and performs the image desaturation, accessing files from the local static/images path.

    Open a new terminal and navigate to the main directory

    # Run the consumer
    python3 image-service.py

2. Run the FastAPI Producer

This service handles file uploads, saves them to the local disk, and sends a message to Redpanda.

    Open a third terminal and navigate to the main directory

 
    # Run the server
    uvicorn server:app

    The web application will be accessible at http://localhost:8000.

🧹 Cleanup

To stop and remove the infrastructure containers when you are done:

docker compose down

To exit the Python virtual environment in a terminal, simply run deactivate.
