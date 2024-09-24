# Getting Started with the Industry Toolkit

This guide will walk you through the complete process of installing the Industry Toolkit, creating an API, generating a server to host the API, and deploying it. Follow the steps below to set up your API and server in AWS.

## Steps Overview

1. [Install the Industry Toolkit](#install-the-industry-toolkit)  
2. [Create a Service Pipeline](#create-a-service-pipeline)  
3. [Deploy Your Service](#deploy-your-service)  

---

## <a name="install-the-industry-toolkit"></a>Install the Industry Toolkit

This is the first step in setting up the Industry Toolkit in your AWS account. The toolkit provides tools to define APIs, generate server implementations, and deploy them.

### Prerequisites

Ensure you have the following before proceeding:

- An AWS account with the necessary permissions.
- AWS CLI installed and configured on your local machine.
- Basic understanding of AWS services and CLI.

#### Step 1: Install the Toolkit

To install the Industry Toolkit in your AWS account, follow these steps:

1. **Clone the Toolkit Repository**:  
   Clone the repository containing the Industry Toolkit to your local machine using the following command:
   
   ```bash
   git clone https://github.com/aws/industry-toolkit.git
   ```
2. **Use CDK to Install the Toolkit**:
   ```bash
   cd tools/service-builder/cdk
   cdk synth
   cdk deploy
   ```

3. **Note the Lambda invocation URL**:  
   Keep track of this URL as you will need it to execute the next steps.
   
## <a name="create-a-service-pipeline"></a>Create a Service Pipeline

After installing the toolkit, the next step is to create an API definition along with our pipeline to build client SDKs and a server implementation. In this example we will create a pipeline that creates Typescript and Java client SDKs and a Java server running in the Spring Boot framework. 

Service Pipeline Creation Steps

## <a name="deploy-your-service"></a>Deploy Your Service
