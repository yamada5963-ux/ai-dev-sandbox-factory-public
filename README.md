# AI Dev Sandbox Factory

AI Dev Sandbox Factory is a proof-of-concept application that helps developers create Docker-based development sandboxes from AI-generated configuration data.

## Overview

The application accepts development requirements written in natural language.

Microsoft 365 Copilot is used separately to analyze the requirements and generate JSON configuration data.

The JSON is manually pasted into the Streamlit application.

The application validates the configuration, selects a supported sandbox, and starts Docker containers after user approval.

## Features

- AI-generated JSON configuration import
- Automatic sandbox selection
- Configuration validation
- User approval before Docker execution
- Docker Compose-based sandbox deployment
- PostgreSQL development environment
- FastAPI and PostgreSQL integration
- LocalStack S3 environment
- S3 file upload and listing
- HTML preview from LocalStack S3

## Supported Environments

| Environment | Description |
|---|---|
| PostgreSQL | PostgreSQL database sandbox |
| FastAPI | Python FastAPI with PostgreSQL |
| LocalStack | Local AWS S3-compatible environment |

## Technologies

- Python
- Streamlit
- Docker
- Docker Compose
- PostgreSQL
- FastAPI
- LocalStack
- Microsoft 365 Copilot (optional, external to this application)

## Requirements

- GitHub account
- GitHub Codespaces or a compatible development environment
- Docker and Docker Compose
- Python
- Microsoft 365 Copilot or another tool capable of producing the required JSON

## Getting Started

### 1. Open the repository

Open this repository on GitHub.

### 2. Create a Codespace

Select:

Code → Codespaces → Create codespace on main

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Configure environment variables

```bash
cp .env.example .env
```

Edit `.env` and replace the sample password with a strong password.

Never commit `.env` to GitHub.

### 5. Start Streamlit

```bash
streamlit run app.py --server.address 0.0.0.0
```

Open the forwarded port 8501.

## Example AI Configuration

```json
{
  "language": "Python",
  "framework": "FastAPI",
  "database": "PostgreSQL",
  "container": "Docker"
}
```

For LocalStack S3:

```json
{
  "language": "Python",
  "framework": "なし",
  "database": "S3",
  "container": "Docker"
}
```

## How to Use

1. Enter development requirements.
2. Generate JSON using Microsoft 365 Copilot or another AI tool.
3. Paste the JSON into the Streamlit application.
4. Apply the AI configuration.
5. Review the selected sandbox.
6. Confirm configuration validation.
7. Approve the deployment.
8. Start the Docker sandbox.
9. Verify the running containers.
10. Test the environment.

## Security Notes

This project is a proof of concept.

- Do not store passwords or API keys in source code.
- Do not commit `.env`.
- Do not expose development containers directly to the internet.
- Use appropriate authentication and access controls.
- Review Docker resource limits before production use.

## Limitations

- AI API integration is not implemented.
- JSON configuration is manually imported.
- Only predefined sandbox templates are supported.
- Arbitrary application code generation is not supported.
- The application is intended for development and demonstration purposes.

## License

License information will be added before public release.

## Docker Network Setup

The application automatically checks and creates the Docker network
`ai-sandbox-network` when starting PostgreSQL or FastAPI.

Manual network creation is normally not required.

If automatic network creation fails, run:

```bash
docker network create ai-sandbox-network
```

## Environment Configuration

The application reads environment variables from the `.env` file
located in the repository root.

Before starting PostgreSQL or FastAPI, create `.env`:

```bash
cp .env.example .env
```

Edit the password in `.env` and use a strong, unique value.

Do not commit `.env` to GitHub.