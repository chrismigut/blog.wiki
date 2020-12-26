**Goal:**
> **GitHub allows static website hosting at no additional cost** and simple to setup. All the end user has to do is have a GitHub repo with an index.html file and click of a button will be hosted online. **GitHub refers this as GitHub Pages** and follow this [link](https://pages.github.com/) to get started. 

> We're going to focus on the next part related to the url that is displayed. What happens if you want to create a website either for a blog or suite of pages for documentation for some project. By default, the url will look something like http://<**_github account_**>.github.io/<**_repo name_**>/ as an example this repo would be reference by default as https://chrismigut.github.io/blog/. But, what happens if I already own a domain (binarybyte.services) and wish the url to look something like https://blog.binarybyte.services instead. Where the blog is a sub domain of domain I already own. 

> In this guide, we'll be using AWS Route53 to set this up. And not only will we have the default domain routed to our custom domain, but will also setup https. 

**Assumptions:**
You already have...
* A domain already setup in AWS Route53.
* A GitHub repository with GitHub Pages enabled. 

**Steps:**