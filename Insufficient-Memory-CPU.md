By default, minikube virtual machine uses only 1 CPU and 1Gi Memory.

### Solution:
Set flags "cpu" and "memory" to change to capacity:

kubectl start --cpu xxx --memory yyy

### Note:
Delete the current cluster to reset the capacity 
