**Goals:**
Walk through the steps of setting up a domain purchased outside of AWS to work with Route 53. 

In this example, the domain was purchased from [namecheap (domain registrar)](https://www.namecheap.com/). The following steps should be somewhat similar if you purchased your domain from some other registrar. 

**Cost**
* The cost to associated with this guide, is the cost of purchasing the domain and the hosted zone within AWS Route53. 
* Each hosted zone is $0.50 per month within AWS Route53.

**Steps:**
1. Purchase domain from external domain registrar. 
2. Create Hosted zone within AWS Route53 using domain name purchased.
3. Modify the nameservers within the domain registrar to point to AWS Route53. 
***
**1. Purchase domain:**

1. Create account with with preferred registrar, in this case namecheap.
> During the signup process, provided a real email address that you will be using. 
> After the purchase of a domain, you'll receive an email to verify that email account.
2. Once your account is created, you can search for a domain to purchase. Namecheap provides a [step by step guide](https://www.namecheap.com/support/knowledgebase/article.aspx/360/15/how-do-i-purchase-a-domain-on-sale/) on the purchasing process.
3. Once the domain is purchased, you will be able to view your domains under your profile dashboard. In the case below, we'll be taking a look at the .stream domain. 
> ![profile dashboard from domain registrar](https://github.com/chrismigut/blog/blob/gh-pages/pictures/setup-aws-external-domain/profile-dashboard.png)

4. Click on "manage" next to the domain name. Notice that on the domain dashboard the nameservers listed below. We'll be changing those to AWS Route53 nameservers. 
> ![domain dashboard hosted by domain registrar](https://github.com/chrismigut/blog/blob/gh-pages/pictures/setup-aws-external-domain/domain-dashboard.png)

**2. Create Hosted Zone on AWS Route53:**
1. Login to our AWS account and navigate to Route53.
> If you don't already have an AWS account, the following aws documentation will help: [how to create an dactivate an aws account](https://aws.amazon.com/premiumsupport/knowledge-center/create-and-activate-aws-account/).
2. On the Route53 dashboard, you should see hosted zones. This is were we'll link our domain that we just purchased to AWS.
Click on hosted zones and you should see a button to create a new hosted zone. 
> ![aws route53 dashboard will hosted zones displayed](https://github.com/chrismigut/blog/blob/gh-pages/pictures/setup-aws-external-domain/aws-route53-dashboard.png)
3. Once you clicked on "create hosted zone", you will be shown the following dashboard. Provide the domain name (xyz.com) and optional a description. 
* If you want this domain to be accessed from the internet - select public hosted zone. 
* If this will only be used with your AWS account and VPC - select the private hosted zone. 
> ![hosted zone creation within route53](https://github.com/chrismigut/blog/blob/gh-pages/pictures/setup-aws-external-domain/aws-route53-hosted-zone.png)
4. Once the hosted zone is created, AWS will provide a summary of the hosted zone. Here we'll be able to copy the nameservers that AWS has given us to use. We'll be using all nameservers that AWS provided us. 
> _**Note**: When we paste these nameservers into our domain registrar, we'll want to leave out the period that is appended._
> ![created hosted zone dashboard with hosted zones listed](https://github.com/chrismigut/blog/blob/gh-pages/pictures/setup-aws-external-domain/aws-route53-hosted-created.png)

**3. Modify the nameservers for our domain:**
1. Log back into our account and locate domain.
2. Within the domain dashboard, there should be a section on nameservers. Replace the currently default nameservers with those from AWS Route53. Again, remember to leave off the period that was appended to those servers from AWS. 
> ![setting nameservers to those of aws route53](https://github.com/chrismigut/blog/blob/gh-pages/pictures/setup-aws-external-domain/set-nameservers-domain-dashboard.png)
3. Click the save button (green check mark) and within 24 hours the domain will be routed to AWS Route53. 


***
**Why use AWS Route53?**
Route53 is integrated with a number of other aws services. Route53 handles a number of routing options from fail over to geolocation of requests. Also depending how Route53 is configured, no extra will acquired for incoming requests. For example, if traffic is configured to target an aws load balancer. 

***

**Resources:**
* [AWS Route53 Service](https://aws.amazon.com/route53/)
* [AWS Route53 Documents](https://docs.aws.amazon.com/route53/?id=docs_gateway)