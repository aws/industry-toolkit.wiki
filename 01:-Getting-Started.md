# Getting Started with the Industry Toolkit

> **Info:** The Industry Toolkit is in early access. As such, user interfaces may not be complete and may require manual invocation of certain components.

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
1. **Creating a Config**:
   The [Service Builder](Service-Builder) requires a valid configuration that tells it what to generate. You can configure the types of SDKs that are created and the type of server that's created with this configuration. See the [Service Builder](Service-Builder) page for more information.

   Let's start with a JSON config that will create a pipeline that builds Java and Typescript SDKs and a Java server running in Spring Boot:

   ```json
   {
     "settings": {
       "service_name": "MyService",
       "definition_format": "openapi",
       "definition_version": "3.0",
       "definition_location": "https://raw.githubusercontent.com/aws-samples/industry-reference-models/refs/heads/main/domains/retail/models/cart/model/cart.openapi.yaml",
       "namespace": "com.amazonaws.example",
       "target": "s3://bucket/key",
       "sdks": {
         "typescript": {
           "namespace": "Example"
         },
         "java": {
           "namespace": "com.amazonaws.example"
         }
       },
       "server": {
         "type": "java-spring-boot",
         "config": {
           "java_version": 17,
           "spring_boot_version": "3.3.4"
         }
       }
     }
   }
   ```
2. **Invoke the Server Builder**:
   > Note: Invoking the Server Builder by running a Lambda is temporary. Later releases will contain other methods of running this, including a UI and CLI.
   ```bash
   aws lambda invoke \
     --function-name arn:aws:lambda:REGION:ACCOUNT_ID:function:FUNCTION_NAME \
     --payload '{
       "settings": {
         "service_name": "MyService",
         "definition_format": "openapi",
         "definition_version": "3.0",
         "definition_location": "https://raw.githubusercontent.com/aws-samples/industry-reference-models/refs/heads/main/domains/retail/models/cart/model/cart.openapi.yaml",
         "namespace": "com.amazonaws.example",
         "target": "s3://bucket/key",
         "sdks": {
           "typescript": {
             "namespace": "Example"
           },
           "java": {
             "namespace": "com.amazonaws.example"
           }
         },
         "server": {
           "type": "java-spring-boot",
           "config": {
             "java_version": 17,
             "spring_boot_version": "3.4.4"
           }
         }
       }
     }'

3. **Work with your Project**:  
   Your project is available from the S3 bucket that is specified in your config. You can download it and check it in to source control.

   > Note: Future releases will automatically publish your project to a Git repository.

## <a name="deploy-your-service"></a>Deploy Your Service
