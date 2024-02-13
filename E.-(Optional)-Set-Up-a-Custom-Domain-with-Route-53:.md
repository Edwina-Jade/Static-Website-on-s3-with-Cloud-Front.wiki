
* If you have a domain name, ensure it is registered with Route 53 or can be pointed to its nameservers.
* Go to Route 53 and create a Hosted Zone for your domain.
* Create an "A" record pointing your domain's apex (e.g., [invalid URL removed]) to the CloudFront distribution's domain name.
* Wait for the DNS propagation (usually 24-48 hours).