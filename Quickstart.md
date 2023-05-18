### _**Disclaimer: This project is under heavy development. Everything in this documentation is subject to change.**_

### Local Environment Setup

In this section, you will learn how to set up your local development environment.

> ⚠️ **Warning**
> For now, the ci-framework is only supported on CentOS machines. More platforms will be supported in the future.

First, you need to create and download a pull-secret.

ℹ️ To do so, please visit [this link](https://console.redhat.com/openshift/create/local).

#### Minimum Requirements

- Minimum of 32 GB RAM
- Dist storage: 120 GB 
- 6 cpu

## Steps to Set Up Local Dev Environment

1. **Clone the Repository**

   ```bash
   git clone https://github.com/openstack-k8s-operators/ci-framework.git

2. **Move to the repository folder**

```Bash
cd ci-framework
```
3. **Create a new VM by running**

Before running the following command, make sure to download a pull-secret file from [here](https://cloud.redhat.com/openshift/create/local) and save it at <pull_secret_path>.

```Bash
sudo make local_env_create CIFMW_LOCAL_ENV_PULL_SECRET_PATH=<pull_secret_path>
```
4. **Verify the setup**
If everything goes as expected, you should see the following message:

```Bash
Local environment setup success! VM IP: <ip>. Use 'ssh zuul@<ip>' to connect
```
5. **Ssh into the VM**

```Bash
ssh zuul@<ip>
```

6. **Run the ci-framework**

Navigate to the ci-framework folder

```Bash
cd /home/zuul/src/ci-framework
```
Run the ansible command

```Bash
ansible-playbook -i localhost -c local -e @/home/zuul/src/ci-framework/scenarios/centos-9/local-env.yml deploy-edpm.yml
```