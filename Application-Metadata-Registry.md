### created_by

This is for recording who created the application

### created_date

This is for the created date for the application

### cron_expression

If it is of “type”:”Job” then this is the cron schedule it will run on.

### description

A short description of what this application does

### documentation

Documentation of the application, this will be used to programmatically generate 

### endpoint

The endpoint so far it supports lambda, step_function, and fargate

### endpoint_id

The unique id for the endpoint, for lambda it is lambda name, for step function it is arn, and for fargate it is task definition

### id

unique id of the application, this is used as the primary key to look up the information.

### last_executed

The last executed timestamp of when the application ran last.

### last_updated_by

The email address of the 

### last_updated_date

The timestamp of when this metadata was last updated, this doesn't relate to the code inside the application, only the metadata

### parameters

Any parameters that you would like to send through as the payload, you can override these on execution also.

### schema_definition

You can use this for validation if you want to state what the application expects as a minimum to run, it is helpful in the validation phase before the application gets invoked

### team

The team that is the owner of this application

### title

The Title/Summary of the Application

### type

Type relates to if it is a Job or not, as we need to schedule the jobs

### version

The version of the metadata, each time it changes the version changes for auditing persons and blue-green deployments.

### Locked
If the Application is locked, eg if it can only process one request at a time