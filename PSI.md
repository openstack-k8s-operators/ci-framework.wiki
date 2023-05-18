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

4. **ssh into the instance**

```
ssh cloud-user@<obtained IP> -i ~/.ssh/rhos-jenkins
```

5. **Install ci-framework dependencies**
```
sudo yum -y groupinstall "Development Tools"
sudo yum -y install  qemu-img qemu-kvm libguestfs libguestfs-tools-c wget pip
python3 -m pip install --user ansible jmespath beautifulsoup4

```

6. **Continue with quickstart**

Continue with ci-framework deplyment as described by the 
https://github.com/openstack-k8s-operators/ci-framework/wiki/Quickstart