# Deployment Notes

## Environment

- Local operating system: Windows
- Local Python version: 3.14
- AgentCore runtime: Python 3.13, Linux ARM64
- AWS region: us-east-1
- Deployment type: Direct Code Deploy

## Dependency Compatibility

The following dependency versions were pinned to address compatibility issues:

- strands-agents-tools==0.8.12
- mcp==2.3.0
- playwright==1.58.0

## Deployment Workarounds

The Starter Toolkit's local packaging implementation required two adjustments:

- Dependency resolution was configured to target Linux ARM64 and Python 3.13 to prevent Windows-specific dependencies from entering the deployment package.
- ZIP packaging was adjusted to preserve Linux executable permissions (0755) for the Playwright Node.js binary.

Playwright was subsequently pinned to version 1.58.0 to address a missing Linux system library.

## Configuration and Permissions

AWS resource identifiers and the Gateway endpoint are supplied through environment variables rather than hardcoded in the source code.

Required environment variables:

- GATEWAY_URL
- KB_ID
- MEMORY_ID
- AWS_REGION

The setup_permissions.py script configures additional runtime permissions. The Gateway execution role also requires execute-api:Invoke permissions for the order tracking API.

## Validation

All six functional scenarios returned successful results:

- Order tracking
- Refund processing
- Knowledge Base retrieval
- Cross-session memory
- Loyalty discount calculation
- Live browser retrieval

Browser validation was completed using example.com because the Udacity website returned a navigation timeout.

Validation screenshots and CloudWatch tool execution evidence are available in the validations directory.

The modified local virtual environment and AWS-specific deployment configuration are intentionally excluded from version control.