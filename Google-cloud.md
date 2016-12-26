* Node.js + google cloud storage tuto 
https://cloud.google.com/nodejs/getting-started/using-cloud-storage

* **gcloud** commande line to manage google cloud 
* **gsutil** command line to manage google storage

### Cloud launcher 

https://console.cloud.google.com/launcher
image of popular images : CMS, database... a bi like digital ocean

### Gcloud 

Utily to deploy app on google cloud 
https://cloud.google.com/deployment-manager/docs/deployments/?hl=en_US&_ga=1.257053390.497516360.1482743942
> A deployment is an instantiation of a set of resources that are defined in a configuration. You provide a valid configuration in the request to create the deployment. A deployment can contain a number of resources, across a variety of Google Cloud Platform services. 

The conf is made thanks to a yaml file 
Here is the yaml file of the hello world tuto
```yaml
# [START runtime]
runtime: nodejs
env: flex
# [END runtime]

# Temporary setting to keep gcloud from uploading node_modules
skip_files:
 - ^node_modules$
```