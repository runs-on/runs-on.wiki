## Failed to create instance

This can happen due to multiple reasons:

### Newer instance types sometimes require an automatic account verification

```
⚠️ Failed to create instance with type c7a.4xlarge: PendingVerification: Your request for accessing resources in this region is being validated, and you will not be able to launch additional resources in this region until the validation is complete. We will notify you by email once your request has been validated. While normally resolved within minutes, please allow up to 4 hours for this process to complete. If the issue still persists, then open a support case. [https://support.console.aws.amazon.com/support/home?region=us-east-1#/case/create?issueType=customer-service&serviceCode=account-management&categoryCode=account-verification]
```

This is usually resolved within a few minutes (automatically). So just retry the workflow a few minutes later and it should work. Otherwise open a support case.

### RequestLimitExceeded

This usually happens if you are launching instances too quickly compared to the allowed rate limit for your account. The rate limit mechanism is detailed in https://docs.aws.amazon.com/AWSEC2/latest/APIReference/throttling.html, but this should not longer happen since v1.6.2. RunsOn now defaults to the lowest rate limit (2 RunInstances API call/s max). If your account has a higher quota for those API calls, you can modify the queue size in the CloudFormation stack parameters to take advantage of it.