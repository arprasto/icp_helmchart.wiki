# How to convert your sample web-app to helm chart ?

In this blog we will discuss about how to transform your web-app to a helm chart which can be deployed on IBM Cloud Private(ICP) and/or also on private cluster.

### Note:
We are not going to bind any Watson service here since it is private cloud which is hosted in your premises and not on public IBM Cluster. Therefore in case if you want to integrate any IBM Cloud service, you need to do that using conventional api call mechanism. For reference you can look into [this](https://github.com/arprasto/IBMPublicClusterHelmChart). Alternatively you need to bind the services to your cluster using [these](https://cloud.ibm.com/docs/containers/cs_integrations.html#integrations) steps and update the [deployment.yaml](https://github.com/arprasto/icp_helmchart/blob/master/icphelmchart/templates/deployment.yaml) accordingly.

## Prerequisite
1. Install docker in your dev environment and create an account in [docker](http://docker.com)
2. You must have private cluster either through ICP or on Public IBM Cluster. If you are new to ICP than first complete [this](https://www.ibm.com/cloud/garage/tutorials/cloudnative-microservices-cloud-private) short exercise  to get familiar with ICP. or else browse to your IBM Cloud catalog -> Containers -> [Kubernetes Service](https://cloud.ibm.com/containers-kubernetes/catalog/cluster). 
3. Go through [this](https://cloud.ibm.com/docs/containers/cs_tutorials.html#cs_cluster_tutorial) tutorial to setup cli and to create private cluster or alternatively refer [this](https://github.com/IBM-Cloud/ibm-cloud-developer-tools). After completing this step you will be having **kubectl** and **ibmcloud** command configured.
4. (_this step is only for ICP users_) login to your ICP dashboard than Command Line Tools -> Cloud Private CLI. Download and install **cloudcli pr** command.

## Build the Docker image
1. First create your web-app and create Docker file in same directory. For example please check [icp_helmchart](https://github.com/arprasto/icp_helmchart) dir which contains Dockerfile and application dependent contents.

icp_helmchart<br/>
      |<br/>
      |______templates/<br/>
      |<br/>
      |______Dockerfile<br/>
      |<br/>
      |______app.py<br/>
      |<br/>
      |______requirements.txt<br/>
      .<br/>
      .<br/>
    Here app.py runs a simple Flask based web-app with port as 6111.

2. First build the docker image and push it to public/private docker repository from where it should be pulled without any issue. To build the docker image checkout this git repository and goto icp_helmchart. Execute below command:
**`docker image build -t <docker_username>/<docker-image-name>:<docker-image-tag> .`**
in my case i have given arprasto/userinfoicphelmchart:v2

3. push locally built docker image to docker cloud repo using **`docker push <docker_username>/<docker-image-name>:<tag>`**

## Prepare the Helm chart
1. Update below properties in [values.yaml](https://github.com/arprasto/icp_helmchart/blob/master/icphelmchart/values.yaml) file:

* `image.repository: <docker_username>/<docker-image-name>`
* `image.tag: <docker-image-tag>`
* `service.internalPort: 6111`
* `service.externalPort: 6111`
* `service.nodeport: 31000` this port will be exposed to svc to navigate your app home page through web-browser.

### note:
service.internalPort && service.externalPort should be similar to port specified in app.py. [How it is co-related!!](https://v1-9.docs.kubernetes.io/docs/concepts/services-networking/connect-applications-service/)

2. goto the [icp_helmchart](https://github.com/arprasto/icp_helmchart) directory and run **`helm --debug install icphelmchart --dry-run`** and check all values appeared properly as per [this](https://v1-9.docs.kubernetes.io/docs/concepts/services-networking/connect-applications-service/) document.<br/>
![](https://github.com/arprasto/icp_helmchart/blob/master/__images__/Snip20180403_9.png)<br/>
![](https://github.com/arprasto/icp_helmchart/blob/master/__images__/Snip20180403_10.png)

## Deploy helmchart into IBM private cluster
1. goto your **Resource List** --> **Kubernetes Clusters** --> click your created cluster.<br/>
2. On the followed page you will be seeing below tab:<br/>
![](https://github.com/arprasto/icp_helmchart/blob/master/__images__/Snip20181217_67.png)<br/>
Make sure to execute all steps specified here.</br>
3. run **`ibmcloud regions`** to check the api endpoints of it:<br/>
![](https://github.com/arprasto/icp_helmchart/blob/master/__images__/Snip20180403_12.png)<br/>

4. run **`ibmcloud login -a https://api.<your_cluster_region_name>.bluemix.net`**

5. run **`ibmcloud cs clusters`** to make sure you have successfully connected to your private cluster. Note down `<cluster-name>`

6. goto [icp_helmchart](https://github.com/arprasto/icp_helmchart) directory and run **`helm install icphelmchart`**.
This will install your helmchart into your cluster.

7. To check the running status of helmchart run **`kubectl get all|grep icphelmchart`**<br/>
![](https://github.com/arprasto/icp_helmchart/blob/master/__images__/Snip20180403_13.png)<br/>

     If your pod is not in running state than check the root cause of it by running **`kubectl --tail=1000 logs <pod-id>`**. For example in above screenshot i can see the logs by running **`kubectl --tail=1000 logs icphelmchart-7b8dcd9685-p628p`**

7. run **`ibmcloud cs workers <cluster-name>`** to check public and private ip of your cluster.<br/>
![](https://github.com/arprasto/icp_helmchart/blob/master/__images__/Snip20180403_14.png)<br/>

8. now go to your web browser and navigate to web-app home page through **`http://<worker-public-ip>:<nodeport>`** 
<br/>
### Note: 
if you have not changed [nodeport](https://github.com/arprasto/icp_helmchart/blob/83c4bb8e5877adc0c82301627325eb7c4805ce9e/icphelmchart/values.yaml#L15) than you can give 31000 as nodeport.<br/>


## Deploy helm chart into ICP through dashboard
1. goto your parent directory one before helming directory
for example in my case
 
icp_helmchart/ <br/>
         |<br/>
         |_____ helmrepo/        <------------ this dir will contain helm package and index.yaml <br/>
         |<br/>
         |_____ icphelmchart/            <------------- this dir is actual helm chart impl.<br/>
 
2. cd to icp_helmchart and do **`helm package icphelmchart`**
      this will build a `<helm-name>.tgz` file.
3. mv <helm-name>.tgz to helmrepo/
 
4. before next step publish your github repo where you want to push your helm chart. Publish your git repository by going through [this](https://docs.helm.sh/developing_charts/#github-pages-example) guide. for example in my case published directory is https://arprasto.github.io/icp_helmchart/helmrepo/
 
5. now we need to create the index.yaml which will be used to integrate your own helm repo to your ICP. to do this go to your icp_helmchart/ dir and run below cmd:<br/>
**`helm repo index ./helmrepo --url http://<your-published-helm-repo-url-of-git>`**<br/>
 <br/>
       This will generate an index.yaml file inside your helmrepo/ directory.
 
6.  Push your above changes to github.
 
7. Now to add your own helm dir to ICP, login to ICP dashboard and Manage -> Helm Repositories -> Add Repository. give name and published repo URL and add it.
 
8. Sync Repositories.
 
9. Catalog -> helm chart. Here you will see your helm chart published.

## Deploy helm chart into ICP through shell prompt
1. **`bx pr init`**<br/>
![](https://github.com/arprasto/icp_helmchart/blob/master/__images__/Snip20180404_15.png)<br/>

2. **`bx pr login`**<br/>
![](https://github.com/arprasto/icp_helmchart/blob/master/__images__/Snip20180404_16.png)<br/>

3. **`bx pr clusters`** this will show the `<cluster-name>`<br/>
![](https://github.com/arprasto/icp_helmchart/blob/master/__images__/Snip20180404_17.png)<br/>

4. **`bx pr cluster-config <cluster-name>`** <br/>
![](https://github.com/arprasto/icp_helmchart/blob/master/__images__/Snip20180404_18.png)<br/>

5. Add your helm repository using **`helm repo add <alias-name> <published-repo-url>`** <br/>
![](https://github.com/arprasto/icp_helmchart/blob/master/__images__/Snip20180404_19.png)<br/>

6. Update your helm repo to synch it with your ICP using **`helm repo update`** <br/>
![](https://github.com/arprasto/icp_helmchart/blob/master/__images__/Snip20180404_20.png)<br/>

7. Now give a search to check if you can see your helm chart in local helm repo using **`helm search <helm-chart-name>`** <br/>
![](https://github.com/arprasto/icp_helmchart/blob/master/__images__/Snip20180404_21.png)<br/>
  At this point you should be able to see your helmchart to be listed. If not please resync or check if your changes checked inn to git.

8. you can now install your helm chart into your ICP cluster using **`helm install <helm-chart-name>`**