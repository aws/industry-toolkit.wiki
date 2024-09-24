# Install the Industry Toolkit

This is the first step in setting up the Industry Toolkit. In this step, you'll install the toolkit into your AWS account, which will provide the necessary tools to create, implement, and deploy APIs.

## Steps Overview

1. **Install the Industry Toolkit**  
2. [Create an API](#create-an-api)  
3. [Create a Server](#create-a-server)  
4. [Deploy](#deploy)  

*You are currently on Step 1: Install the Industry Toolkit*

---

## Prerequisites

Before installing the Industry Toolkit, ensure you have the following:

- An AWS account with sufficient permissions to deploy resources.
- AWS CLI installed and configured on your machine.
- Basic familiarity with AWS services and CLI commands.

## Step 1: Install the Toolkit

To install the Industry Toolkit in your AWS account, follow these steps:

1. **Clone the Toolkit Repository**:  
   Clone the repository containing the Industry Toolkit to your local machine using the following command:
   
   ```bash
   git clone https://github.com/aws/industry-toolkit.git
   cd tools/service-builder/cdk
   cdk synth
   cdk deploy
   ```

2. **Note the Lambda invocation URL**:  
   Keep track of this URL as you will need it to execute the next steps.
   
### Next Steps

Once the toolkit is installed, you're ready to start creating your API. Proceed to the next step to define your API.

***

Next: [Create an API](https://github.com/aws/industry-toolkit/wiki/01%3A-Getting-Started/_edit#create-an-api)