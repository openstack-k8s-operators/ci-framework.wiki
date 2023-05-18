### _**Disclaimer: This project is under heavy development. Everything in this documentation is subject to change.**_

### Create a PSI instance

## Steps
1. **Download openrc.sh**

```
source openrc.sh
```

2. **Create VM**
Currently ci-framework is running on CentOS stream 9. Minimal requirements are. 
* RAM 32 G (64Gb is preferred) 
* disk 100 G
* cores 12

```
openstack server create --flavor ocp4-compute-large --image CentOS-Stream-9-latest --key-name rhos-jenkins --network provider_net_cci_6 --security-group default e2e-edpm-deployment
```

3. **Obtain the instance IP**

Wait until 

```
openstack server show e2e-edpm-deployment-1 -f value -c status
```
command returns "ACTIVE" and reveal the instance IP 

```
openstack server show e2e-edpm-deployment -f value -c addresses
```
