# Calculator Hosted Agent Sample

This sample demonstrates the construction of a hosted agent workflow using the Agent Framework. It features a calculator agent to illustrate best practices for agent orchestration and interaction.

## Project Structure

| File             | Description                                                                               |
| ---------------- | ----------------------------------------------------------------------------------------- |
| `main.py`        | Main application file that builds the LangGraph workflow and runs the calculator agent.   |
| `agent.yaml`     | Agent configuration file with metadata, environment variables, and resource definitions.  |
| `requirements.txt` | Python dependencies required for the agent.                                             |
| `Dockerfile`     | Container configuration for deploying the agent.                                          |
| `.env`           | Stores environment configuration (not committed to version control).                      |
| `sample.env`     | Template for environment variables with documentation.                                    |
| `test/test.http` | HTTP test requests for validating the agent's functionality.                              |

## Prerequisites

- Python 3.10 or higher.
- A Microsoft Foundry Project and a model deployment.

## Setup and Installation

1. Creating virtual environments

   ```bash
    python -m venv .venv
   ```

2. Activate the virtual environment

   ```bash
   # PowerShell
   ./.venv/Scripts/Activate.ps1

   # Windows cmd
   .venv\Scripts\activate.bat

   # Unix/MacOS
   source .venv/bin/activate
   ```

3. Install dependencies

   ```bash
   pip install -r requirements.txt
   ```

4. Create or update the `.env` file with your Azure OpenAI configuration

   ```bash
   # Your Azure OpenAI endpoint
   AZURE_OPENAI_ENDPOINT="https://your-resource-name.openai.azure.com/"

   # Your model deployment name
   AZURE_AI_MODEL_DEPLOYMENT_NAME="gpt-4o-mini"

   # (Optional) Azure OpenAI API version
   AZURE_OPENAI_API_VERSION="2024-02-01"

   # (Optional) Application Insights connection string for telemetry
   APPLICATIONINSIGHTS_CONNECTION_STRING="InstrumentationKey=xxxxx;IngestionEndpoint=https://xxxxx.in.applicationinsights.azure.com/"
   ```

   **Important**: Never commit the `.env` file to version control. Add it to your `.gitignore` file.

## Local Testing

This sample authenticates using [DefaultAzureCredential](https://aka.ms/azsdk/python/identity/credential-chains#usage-guidance-for-defaultazurecredential). Ensure your development environment is configured to provide credentials via one of the supported sources, for example:

- Azure CLI (`az login`)
- Visual Studio Code account sign-in
- Visual Studio account sign-in
- Environment variables for a service principal (AZURE_TENANT_ID, AZURE_CLIENT_ID, AZURE_CLIENT_SECRET)

Confirm authentication locally (for example, az account show or az account get-access-token) before running the sample.

### Running the Agent Locally

To run the agent locally:

```bash
python main.py
```

The agent will start on port 8088. You can test it using the provided HTTP tests in `test/test.http` or by submitting requests to `http://localhost:8088/responses`.

**Example request:**
```bash
curl -X POST http://localhost:8088/responses \
  -H "Content-Type: application/json" \
  -d '{"conversation_id": "test-123", "input": "What is 15 + 27?"}'
```

## Deployment

To deploy the hosted agent:

1. Open the Visual Studio Code Command Palette and run the `Microsoft Foundry: Deploy Hosted Agent` command.
2. Configure the deployment settings by selecting your target workspace and defining any additional deployment parameters as needed.
3. Upon successful deployment, the hosted agent will appear in the `Hosted Agents (Preview)` section of the Microsoft Foundry extension tree view.
4. Select the deployed agent to access detailed information and test functionality using the integrated playground interface.

## MSI Configuration in the Azure Portal

This sample requires the Microsoft Foundry Project to authenticate using a Managed Identity when running remotely in Azure. Grant the project's managed identity the required permissions by assigning the built-in [Azure AI User](https://aka.ms/foundry-ext-project-role) role.

To configure the Managed Identity:

1. In the Azure Portal, open the Foundry Project.
2. Select "Access control (IAM)" from the left-hand menu.
3. Click "Add" and choose "Add role assignment".
4. In the role selection, search for and select "Azure AI User", then click "Next".
5. For "Assign access to", choose "Managed identity".
6. Click "Select members", locate the managed identity associated with your Foundry Project (you can search by the project name), then click "Select".
7. Click "Review + assign" to complete the assignment.
8. Allow a few minutes for the role assignment to propagate before running the application.

## Troubleshooting

### Images built on Apple Silicon or other ARM64 machines do not work on our service

We **recommend using `azd` cloud build**, which always builds images with the correct architecture.

If you choose to **build locally**, and your machine is **not `linux/amd64`** (for example, an Apple Silicon Mac), the image will **not be compatible with our service**, causing runtime failures.

**Fix for local builds**

Add this line at the top of your `Dockerfile`:

```dockerfile
FROM --platform=linux/amd64 python:3.12-slim
```

This forces the image to be built for the required `amd64` architecture.

## Additional Resources

- [Microsoft Agents Framework](https://learn.microsoft.com/en-us/agent-framework/overview/agent-framework-overview)
- [Managed Identities for Azure Resources](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/)
