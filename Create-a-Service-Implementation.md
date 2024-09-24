# Creating a Service Implementation

In this step, we will take the service definition created earlier and generate a server running in Java using the Spring Boot framework. The generated server will contain all of the operations from the service definition, mapped to a URI of our choice.

## Prerequisites

Before proceeding with this step, ensure you have installed the Industry Toolkit into your account. If you haven't done so already, follow the instructions [here](#).

## Configuration for Service Generation

The configuration for generating the service is a JSON document containing the following fields:

| **Setting**           | **Description**                                                              | **Default**  |
|---------------------|------------------------------------------------------------------------------|--------------|
| `spring_version`     | The version of Spring Boot to use for the generated service.                 | `3.3.4`      |
| `java_version`       | The version of Java to use for the generated service.                        | `17`         |
| `namespace`          | The Java namespace to use in the generated code.                             | None (required) |
| `base_uri`           | The base URI for the generated service.                                      | None (required) |
| `project_type`       | The type of project to create (for this step, it will be `java-spring-boot`).| None (required) |
| `api_definition_uri` | The URI where the OpenAPI or service definition file can be retrieved.       | None (required) |

### Sample JSON Configuration

```json
{
  "project_type": "java-spring-boot",
  "api_definition_uri": "https://example.com/myapi.yaml"
  "namespace": "com.example",
  "spring_version": "3.3.4",
  "java_version": "17",
  "base_uri": "/api/v1",
}
```

### Creating the Project

To create the project, invoke the Service Builder Lambda function with the JSON configuration shown above. The generated service will be placed in the specified S3 bucket output.

```bash
aws lambda invoke \
    --function-name my-service-builder-lambda \
    --payload '{
        "spring_version": "3.3.4",
        "java_version": "17",
        "namespace": "com.example",
        "base_uri": "/api/v1",
        "project_type": "java-spring-boot",
        "api_definition_uri": "https://example.com/myapi.yaml"
    }' \
    response.json
```

### Supported Server Types

The following server types are currently supported by the toolkit. For each type, you can find more documentation by following the link provided.


| **Type**           | **Description**                                                       | **Docs**.            |
|---------------------|----------------------------------------------------------------------|----------------------|
| Java (Spring Boot) | A Java-based server using the Spring Boot framework. | [More Info](#)