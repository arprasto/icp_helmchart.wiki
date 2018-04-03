# How to convert your sample web-app to helm chart ?

In this blog we will discuss about how to transform your web-app to a helm chart which can be deployed on IBM Cloud Private(ICP) and/or also on private cluster.

### Note:
We are not going to bind any Watson service here since it is private cloud which is hosted in your premises and not on public IBM Cluster. Therefore in case if you want to integrate any IBM Cloud service, you need to do that using conventional api call mechanism. For reference you can look into [this](https://github.com/arprasto/IBMPublicClusterHelmChart)

## Prerequisite
1. You must have private cluster either through ICP or on Public IBM Cluster. If you are new to ICP than first complete [this](https://www.ibm.com/cloud/garage/tutorials/cloudnative-microservices-cloud-private) short exercise  to get familiar with ICP. or else browse to your IBM Cloud dashboard -> Containers -> [create cluster](https://console.bluemix.net/containers-kubernetes/catalog/cluster/create). 
2. Go through [this](https://console.bluemix.net/docs/containers/cs_tutorials.html#cs_cluster_tutorial) tutorial to setup cli and to create private cluster. After completing this step you will be having **kubectl** and **bx** command configured.
3. (_this step is only for ICP users_) login to your ICP dashboard Command Line Tools -> Cloud Private CLI. Download and install **bx pr** command.

## Making the Helm chart
1. 