## WHAT IS EKS?
> Elastic Kubernetes is a service provided by the AWS to create and manage cluster(s) on the public cloud.They also provide provisions to use other AWS services as well,such as the load balancer,IAM and VPC.Here we are going to use the eksctl-the official CLI for managing the EKS services.W ecan automate the deployment,scale it and manage the containerized applications.They run it across multiple availability zones.

### ![EKS](https://miro.medium.com/max/800/1*EW-5IJ3TJX1q8GnRNI_P-Q.jpeg)

### INSTALLATION OF EKSCTL
![eksctl](https://2.bp.blogspot.com/-R0ps4hxwdx8/XFuMFaG0xKI/AAAAAAAAMhE/1_rm3-Jh1UMo2l94A_HmU_IJecn6Z3NDwCLcBGAs/w1200-h630-p-k-no-nu/logo-eks-eksctl.png)
> In order to install the eksctl on windows using Chocolatey run the command given below:
`chocolatey install -y eksctl`

> to upgrade the existing pack use the command
`chocolatey upgrade -y eksctl`

> to check whether eksctl is installed run the command
`eksctl version`

> At the same time install and config kubectl 

***

IT IS IMPORTANT TO CONFIGURE YOUR AWS ACCOUNT THROUGH THE CLI TO PERFORM THE FOLLOWING:

    `aws configure`
the above command helps instigating the configuration
your prompt might look like the one shown below:

    [profile adminuser]
        aws_access_key_id = adminuser access key ID
        aws_secret_access_key = adminuser secret access key
        region = aws-region


***

### CREATING A CLUSTER
  We could config a yml file to create a cluster as shown below:

    apiVersion: eksctl.io/v1alpha5
    kind: ClusterConfig

    metadata:
      name: taskcluster
      region: ap-south-1

    nodeGroups:
      - name: ng-1
        instanceType: t2.micro
        desiredCapacity: 2
        ssh:
          publicKeyName: key
  
      - name: ng-2
        instanceType: t3.small
        desiredCapacity: 2
    
        ssh:
          publicKeyName: key

This process will take a little time.While it is being created one could observe the process in the CloudFormation tab in the AWS console.
We could also create managed node groups.You could create any number of managed node groups in a single cluster.Managed groups are those which automate the provisioning of the managed nodes.It is a part of an autoscaling group managed by the AWS.If the managed node groups face any health issues we recieve a notification.
We also have the provision to select the subnet(s) if needed instead of the default subnet.

just add the following codes to your config file while creating the cluster.

    vpc:
      subnets:
        private:
          ap-south-1a: { id: subnet-0ff156e0c4a6d300c }
          ap-south-1b: { id: subnet-0549cdab573695c03 }
          ap-south-1c: { id: subnet-0426fb4a607393184 }

mention the subnet id in which you want to create the cluster.


***

After creating the cluster we could access the containers using kubectl.Update the kubernetes config file (sometimes it is done automatically).If not you can do it with the help of the following command.
    aws eks update-kubeconfig --name taskcluster

after this we could run kubectl commands and deploy,create pods.For example,if we have a need to deploy a website and make it public we could do the following.,
`kubectl get pods #to check the no.of pods running
`


`kubectl create deployment --name <nameyouwant>  --image=imagename   #to create/deploy a pod`

You could also get the required image from the docker repo.
When a cluster is being created an EBS is attatched to the cluster automatically,


***
![efs](https://images.app.goo.gl/RVLQ8vpLh1Fncn5A7)

Create a file system with help of the following command as an example.,

    aws efs create-file-system --encrypted --tags myfile --cli-input-yaml --performance-mode generalpurpose


Now it is time to map the file using efs provisioner,create Persistant volume and a PVC

![provisioner](https://images.app.goo.gl/Ay3noueWnaAGJidd6)

use the following command as examples and make your own;

    apiVersion: v1
    kind: ConfigMap
    metadata:
      name: efs-provisioner-config
      namespace: storage
    data:
      file.system.id: fs-e8a62c39
      aws.region: ap-south-1
      provisioner.name: aws.io/aws-efs
    ---
    kind: StorageClass
    apiVersion: storage.K8s.io/v1
    metadata: 
      name: storageclass
    provisioner: aws.io/aws-efs
    ---
    kind: PersistantVolumeClaim
    apiversion: v1
    metadata: 
      name: pvc-efs
      namespace: python
      annotations:
        volume.beta.kubernetes.io/storage-class: "storageclass"
    spec:
      accessModes:
        - ReadWriteMany
      resources:
        requests:
          storage: 10Gi

***

 now it is time to deploy a efs provisioner

    `kind: Deployment
     apiVersion: apps/v1
     metadata:
       name: provisioner
     spec:
       selector:
         matchLabels:
           app: provisioner
       replicas: 1
       strategy:
         type: Recreate
       template:
         metadata:
           labels:
             app: provisioner
         spec:
           containers:
             - name: efs-provisioner
               image: quay.io/external_storage/efs-provisioner:v0.1.0
               env:
                 - name: FILE_SYSTEM_ID
                   value: fs-e8a62c39
                 - name: AWS_REGION
                   value: ap-south-1
                 - name: PROVISIONER_NAME
                   value: aws.io/aws-efs
               volumeMounts:
                 - name: pvvolume
                   mountPath: /persistentvolumes
            volumes:
              - name: pv-volume
                nfs:
                  server: fs-e8a62c39.efs.ap-south-1.amazonaws.com
                  path: /`


***

Dont forget to expose the website deployed.Configure the website according to the use.

### FARGATE CLUSTER AND ITS CREATION

> With the help of Fargate we no longer have to choose server types and scale node groups.Each pod running on Fargate doesn"t share its resources or it"s network interface with any other pod.This service is available only in certain regions.

![fargate](https://d1.awsstatic.com/re19/FargateonEKS/Product-Page-Diagram_Fargate@2x.a20fb2b15c2aebeda3a44dbbb0b10b82fb89aa6a.png)

> now let's look at an example where we are going to create a nodegroup and two fargate profiles with specified namespaces using the config file.

    apiVersion: eksctl.io/v1alpha5
    kind: ClusterConfig

    metadata:
      name: fargate-cluster
      region: ap-south-1

    nodeGroups:
      - name: ng-1
        instanceType: t2.micro
        desiredCapacity: 1

    fargateProfiles:
      - name: fp-default
        selectors:
          - namespace: default
          - namespace: kube-system
      - name: fp-dev
        selectors:
          - namespace: dev
            labels:
              env: dev
              checks: passed


***

This task was assigned by Mr.Vimal Daga for the completion of the EKS training.I am duty bound to thank him and the LinuxWorld Informatics team for this oppurtuniy to develop the ourselves.
