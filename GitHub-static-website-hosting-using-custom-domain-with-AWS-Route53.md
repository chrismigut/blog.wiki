**Goal:**
> **GitHub allows static website hosting at no additional cost** and simple to setup. All the end user has to do is have a GitHub repo with an index.html file and click of a button will be hosted online. **GitHub refers this as GitHub Pages** and follow this [link](https://pages.github.com/) to get started. 

> We're going to focus on the next part related to the url that is displayed. What happens if you want to create a website either for a blog or suite of pages for documentation for some project. By default, the url will look something like http://<**_github account_**>.github.io/<**_repo name_**>/ as an example this repo would be reference by default as https://chrismigut.github.io/blog/. But, what happens if I already own a domain (binarybyte.services) and wish the url to look something like https://blog.binarybyte.services instead. Where the blog is a sub domain of domain I already own. 

> In this guide, we'll be using AWS Route53 to set this up. And not only will we have the default domain routed to our custom domain, but will also setup https. 

**Assumptions:**
You already have...
* A domain already setup in AWS Route53.
* A GitHub repository with GitHub Pages enabled. 

**Steps:**

***

**GitHub:**

> After following the steps outlined by the GitHub documentation.
> At the root of your repo, you want to make sure that you have created a file name **CNAME**. 

> Within this file, you will have the subdomain that this repo will be referenced.  
> ![cname file created with subdomain listed within github](https://github.com/chrismigut/blog/blob/gh-pages/pictures/setup-aws-github-pages/create-cname-file-within-github.png)

**AWS:**
1. Login into your AWS account and navigate to Route53.
2. Go to the your host zone that is already attached to your domain. 
3. Create a new record.
> At this point we have two options, if we only want either http or https.
> * **Http**, we'll create an **'A' Record type**.
> * **Https**, we'll create an **CNAME Record type**. 

**Setup Http record:**
> Will need to grab the GitHub ip address from 
[GitHub pages reference documentation](https://docs.github.com/en/free-pro-team@latest/github/working-with-github-pages/managing-a-custom-domain-for-your-github-pages-site).

> At the time of writing, those ip addresses are as follows:
> * 185.199.108.153
> * 185.199.109.153
> * 185.199.110.153
> * 185.199.111.153

> And paste those ip addresses under value box in the A record type. 

> ![github pages ip addresses for 'a record' type](https://github.com/chrismigut/blog/blob/gh-pages/pictures/setup-aws-github-pages/create-http-a-record-route53.png)
 


**Setup Https record:**
> We'll create a CNAME record and provide our account information, <**account name**>.github.io 
> ![our github account for cname record](https://github.com/chrismigut/blog/blob/gh-pages/pictures/setup-aws-github-pages/create-https-cname-record-route53.png)

> We can verify that the record has been created in the hosted zone dashboard.
> ![verify record creation in route53](https://github.com/chrismigut/blog/blob/gh-pages/pictures/setup-aws-github-pages/record-created-cname-route53.png)

**GitHub:**
> Once we have created our record in Route53, we will head back to GitHub repo. 
> Go to repo settings and back to the GitHub Pages section. 

> Once you check to enable Https, you will see the publish url change to reflect the custom domain. 
> ![enable https within github pages](https://github.com/chrismigut/blog/blob/gh-pages/pictures/setup-aws-github-pages/https-enabled-github-pages.PNG)


***
**End Result:**

If someone either references the original GitHub link to the repo or uses the custom domain - they will be forward to the new url. 

![end result, traffic is routed to new domain](https://github.com/chrismigut/blog/blob/gh-pages/pictures/setup-aws-github-pages/end-result-custom-domain.png)

