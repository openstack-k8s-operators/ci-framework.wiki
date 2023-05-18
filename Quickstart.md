### Local environment setup

In this section, you will be setting up your a dev environment for local development.

> **Warning**
> For now, the ci-framework is only supported on CentOS machines.
> More will follow

To set up a local dev environment you will need to follow several steps.
Before you can do so, you will need to create and download a pull-secret.

> To do so, head over to https://console.redhat.com/openshift/create/local

#### Minimum requirements

- 32 gb of RAM minimum

## Steps to set up local dev environment

1. Clone the repository

```Bash
git clone https://github.com/openstack-k8s-operators/ci-framework.git
```
2. Move to the repository folder

```Bash
cd ci-framework
```
3. Create a new VM by running:

> Make sure to download a pull-secret file from https://cloud.redhat.com/openshift/create/local 
and saving at <pull_secret_path> before running the following command

```Bash
sudo make local_env_create CIFMW_LOCAL_ENV_PULL_SECRET_PATH=<pull_secret_path>
```
4. If all goes as expected, you should see the folling message

```Bash
Local environment setup success! VM IP: <ip>. Use 'ssh zuul@<ip>' to connect
```
5. Ssh into your newly created VM.

```Bash
ssh zuul@<ip>
```

6. Run the ci-framework

Navigate to the ci-framework folder

```Bash
cd /home/zuul/src/ci-framework
```
Run the ansible command

```Bash
ansible-playbook -i localhost -c local -e @/home/zuul/src/ci-framework/scenarios/centos-9/local-env.yml deploy-edpm.yml
```