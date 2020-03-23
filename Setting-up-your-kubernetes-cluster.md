This document lists the steps to be followed to create your own k8s cluster

## Prerequisites
Ansible (latest version) -> ```ansible --version```

python 3 -> ```python3 --version```

pip3 (latest version) -> ```pip3 --version```

Account setup in TACC, access to jetstream API

Authentication file (openrc) -> ```source openrc.sh```

Terraform (version 0.11.14) -> ```terraform --version```

## Begin the installation steps

```
git clone --single-branch --branch master-k8s-cluster https://github.com/airavata-courses/HogwartsRejects.git
```

Give the unique name for the cluster. If you have already sourced the openrc file then you can use $OS_USERNAME or if you want the cluster to be create in your username then user $USER

```
cd HogwartsRejects/terraform_scripts
export CLUSTER=$OS_USERNAME
cp -LRp inventory/gkiran inventory/$CLUSTER
cd inventory/$CLUSTER
```

Now in this folder you will find the file called ```cluster.tf``` which governs the properties of the machine. I have already set up all the parameters except network name. You need to change the network name to the unique network name it is preferably what you have provided for ```$CLUSTER```. You can see the value of ```$CLUSTER``` if you already have set it up using ```export``` command by below command.


```
echo $CLUSTER
```

Note: You have to be in the directory i.e., <path to HogwartsRejects>/terraform_scripts/inventory/$CLUSTER

Once editing is done execute

```
bash terraform_init.sh
```

The above command initializes the terraform with the cloud provider libraries. In our case it is openstack.

```
bash terraform_apply.sh
```

The above script creates the k8 cluster on jetstream.

Note: If you get any errors then you need to execute ```bash terraform_destroy.sh``` as terraform doesn't rollback if there are any errors.

Finally, to destroy the cluster

```
bash terraform_destroy.sh
```

Once the cluster is setup you you need k8s to communicate with each other which is done by the ansible script.

Copy the ips that you got from the output of the terraform script. There will be master ip and workers ip.

```
cd ../../
ls  -lrth
```

You should find the file called ```hosts```. Change the ips of masters and workers. If you need to add more wokers please follow the similar naming convention.

To setup k8s cluster run this ansible playbook

```
ansible-playbook -i hosts --become --become-user root k8s-setup-ansible/intial.yml
ansible-playbook -i hosts --become --become-user root k8s-setup-ansible/kube-dependencies.yml
ansible-playbook -i hosts --become --become-user root k8s-setup-ansible/masters.yml
ansible-playbook -i hosts --become --become-user root k8s-setup-ansible/workers.yml
```

Once this is done. ssh into the master and execute

```
kubectl get nodes
```

All the workers should have joined and be in ```READY``` status.
