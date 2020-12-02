# Kubernetes cheat sheet

## Minikube
### Installation
#### Windows
Ensure you have **WSL2** and **docker for WSL2** installed!
##### Using choco
```
choco install minikube kubernetes-cli
```

### Kubernetes cluster dashboard
```
minikube dashboard
```

### Hardware configuration
#### Set memory
```
minikube config set memory 6144
```

#### Set cpu cores
```
minikube config set cpus 4
```

#### Apply configuration
In order to apply the hardware configuration you may have to delete and recreate the cluster

```
minikube delete
minikube start
```

### Trouble shooting
#### Insufficient Memory/CPU

By default, minikube virtual machine uses only 1 CPU and 1Gi Memory.

##### Solution:
Set flags "cpu" and "memory" to change to capacity:
```
kubectl start --cpu xxx --memory yyy
```

##### Note:
Delete the current cluster to reset the capacity 




## Kubectl
### Configuration
#### Config location
##### Windows 
`%UserProfile%/.kube/config`

##### Linux
`~/.kube/config`

#### Install and configure kubectl on WSL 
##### Step 1: Start minikube
```
minikube start
```


##### Step 2: Install distro
Install Ubuntu 20.04 from the microsoft app store

##### Step 3: Start the wsl 
```
wsl -d Ubuntu-20.04
```

##### Step 4: Install kubectl

```
sudo apt-get update && sudo apt-get install -y apt-transport-https
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee -a /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-get install -y kubectl
```

##### Step 5: Copy the kubernetes configuration file from windows to linux
```
cp /mnt/c/Users/<username>/.kube/config ~/.kube/config
```

##### Step 6: Edit the configuration file such that all paths are correct.
This means you have to change `certificate-authority`, `client-certificate` and `client-key` path.
This can be done by replacing the start of the path by `/mnt/c/Users/<username>/`.
Ensure you are using `/` instead of `\`.

```
nano ~/.kube/config
```

