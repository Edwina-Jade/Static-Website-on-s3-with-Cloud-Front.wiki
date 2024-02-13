
* Go to the CloudFront service in the AWS Management Console.
* Click "Create distribution" and select "Web Distribution."
* Under "Origin Settings," choose "Origin Domain Name" and select your S3 bucket.
* Under "Behaviors," set the "Path Pattern" to "/" and make sure the "Origin request processing" and "Cached content" settings are appropriate for your website.
* In the "Distribution Settings" section, choose a name for your distribution and configure SSL/TLS settings (recommended).
* Review and click "Create distribution."