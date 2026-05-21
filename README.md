# experiment-01

A small CloudFormation template that creates a read-only IAM role with an external-ID-gated trust policy. Useful for experimenting with cross-account AWS describe access.

## Deploy

```
aws cloudformation create-stack \
  --stack-name experimental-readonly \
  --template-body file://experimental-readonly-role.yaml \
  --parameters \
    ParameterKey=ExperimentalAccountId,ParameterValue=<trusted-account-id> \
    ParameterKey=ExternalId,ParameterValue=<your-external-id> \
  --capabilities CAPABILITY_NAMED_IAM
```

Or use the AWS Console's CloudFormation quick-create with this template URL.
