Welcome to the cloudtrail-events wiki!


There were no references to the Cloud Trail Events. That is when took help from these two sources.
[flaws.cloud](https://summitroute.com/blog/2020/10/09/public_dataset_of_cloudtrail_logs_from_flaws_cloud/)
[Cloud Trail Event Schema](https://github.com/sheyam/aws-cloudtrail-events-schema)


When writing your custodian rules there may be different fields in requestParameters and responseElements
eg: version and PlatformVersion.

Which would be confusing to determine the field to choose. This is where the event samples would help in the jq filter or JMESPath queries to build and form your policies.

Cheers !!
