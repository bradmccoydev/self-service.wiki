The scheduling works by configuring a cloudwatch rule that is scheduled for when you need to run the application.  All you need to do is point the cloudwatch rule to the scheduling lambda and specify the application id and the application version and then the scheduler will push the message to the queue, where the application consumer will lookup the application metadata table and then process accordingly eg lookup lambda endpoint and then send the payload to the lambda.

We will follow a GitOps modal where the cloudwatch rule will be in the application repo so it is independent of the framework and can be changed in the application repo as needed in cloudformation.

note: you will need the following IAM policies attached to your deployment role:

"events:RemoveTargets",
"events:DescribeRule",
"events:DeleteRule",
"events:PutTargets",
"events:PutRule"

Please Add this code to your repository and update the application id and version:

Terraform:


### Cloudformation:

`ScheduledRule: 
    Type: AWS::Events::Rule
    Properties: 
      Description: "Triggers Bazaar Voice Application"
      ScheduleExpression: "cron(0 12 * * ? *)"
      State: "ENABLED"
      Targets: 
        - 
          Arn: 
            !Sub
                - arn:aws:lambda:ap-southeast-2:${AWS::AccountId}:function:whlau-daas-${env}-scheduler
                - {env: !Ref pEnvironment}
          Input: "{ \"application_id\": \"bazaar\", \"application_version\": \"1\" }"
          Id: "BazaarVoice"
  PermissionForEventsToInvokeLambda: 
    Type: AWS::Lambda::Permission
    Properties: 
      FunctionName: !Sub
                - whlau-daas-${env}-scheduler
                - {env: !Ref pEnvironment}
      Action: "lambda:InvokeFunction"
      Principal: "events.amazonaws.com"
      SourceArn: 
        Fn::GetAtt: 
          - "ScheduledRule"
          - "Arn"`
