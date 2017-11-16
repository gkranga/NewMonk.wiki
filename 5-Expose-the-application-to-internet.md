After the successfull deployment of the POD, expose the POD as a service which is reachable through public IP address. 

For this, run the following command:

`kubectl create -f ecommercesvc.yaml`

validate the result of the service creation. The result should be as shown below:

![](https://github.com/gkranga/teamcgbb/blob/master/images/Svc%20validate.png)