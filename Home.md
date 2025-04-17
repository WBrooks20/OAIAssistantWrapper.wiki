# Welcome to the OAIAssistantWrapper wiki!

***

## Getting Started with OAIAssistantWrapper
Welcome to the OAIAssistantWrapper Wiki! This page will guide you through setting up and using the project.

***


## Overview
OAIAssistantWrapper is a Python package that simplifies interactions with OpenAI's API. It allows you to send messages to an OpenAI assistant and receive responses in a single-threaded conversation.

***

## Installation
Prerequisites
- Python 3.10 or higher
- An OpenAI API key
- An OpenAI Assistant ID

## Steps
1. Clone the repository:
```
git clone https://github.com/wbrooks20/OAIAssistantWrapper.git
cd OAIAssistantWrapper
```
2. Install the required dependencies:
```
pip install -r requirements.txt
```
## Usage
Running the Application
1. Start the application by running the main.py script:
```
python main.py
```
When prompted, enter your OpenAI API key and Assistant ID:
```
Insert OpenAI Key: <your-api-key>
Insert OpenAI Assistant ID: <your-assistant-id>
```
Begin interacting with the assistant by typing your messages:
```
Your message to GPT: Hello!
```
The assistant will respond:
```
2025-01-01 12:00:00: Your message: Hello!
--------------------
2025-01-01 12:00:01: Assistant Response: Hi there! How can I assist you today?
```
Project Structure
```
OAIAssistantWrapper/
├── gpt.py             # Core logic for interacting with OpenAI API
├── main.py            # Entry point for the application
├── requirements.txt   # List of dependencies
├── README.md          # Project documentation
├── LICENSE            # License information
└── .gitignore         # Git ignore rules
```
## Troubleshooting
Common Issues

1. Invalid API Key or Assistant ID:

- Ensure you are using a valid OpenAI API key and Assistant ID.
- Double-check for typos when entering the credentials.
- Dependencies Not Installed:
Run the following command to install all required dependencies:
pip install -r requirements.txt

Python Version Compatibility:
- Ensure you are using Python 3.10 or higher. Check your Python version with:
```
python --version
```
## Contributing
We welcome contributions! If you'd like to contribute:

1. Fork the repository.
2. Create a new branch for your feature or bug fix.
3. Submit a pull request with a detailed description of your changes.

## License
This project is licensed under the MIT License. See the LICENSE file for details.