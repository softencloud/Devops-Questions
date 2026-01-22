1. Basic Cluster & Node Commands

  kubectl version

Explanation: Shows both the client (local tool) and server (cluster API) versions of Kubernetes 

Usage: Verify compatibility before upgrades or troubleshooting version-specific bugs 

   kubectl cluster-info

Explanation: Displays the endpoints of the control plane and core services like DNS 

Usage: Quickly verify if the cluster is up and accessible 

   kubectl get nodes -o wide

Explanation: Lists all nodes with extra details: status, roles, age, version, internal/external IPs, OS image, and container runtime 

Usage: Troubleshoot node-specific issues and check network information 

2. Pod Management Commands


    kubectl get pods

Explanation: Lists pods in the current namespace showing Name, Ready status (e.g., 1/1), Status, Restarts, and Age 

Usage: First step in troubleshooting to see if pods are running or crashing repeatedly 

    kubectl get pods -o wide

Explanation: Provides standard pod info plus the Pod's IP address and the specific Node it is running on].

Usage: Essential for debugging networking or scheduling issues 

    kubectl get pods -l <label>=<value>

Explanation: Filters and lists pods that match a specific label (e.g., app=backend) 

Usage: Focus on a specific part of an application without seeing unrelated pods

   kubectl get pod <pod-name>

Explanation: Shows status information for only one specific pod 

  kubectl describe pod <pod-name>

Explanation: Gives an in-depth view including metadata, container states (exit codes), conditions, and a chronological Events section.

Usage: The go-to command for finding out why a pod is failing (e.g., ImagePullBackOff or CrashLoopBackOff) 

   kubectl logs <pod-name>

Explanation: Retrieves the standard output/error logs from the container 

Usage: Used to see application-level errors or connection failures 

   kubectl exec -it <pod-name> -- bin/bash

Explanation: Opens an interactive shell inside a running container 

Usage: Used to inspect the container’s filesystem, configuration files, or database connections directly 

   kubectl delete pod <pod-name>

Explanation: Manually removes a pod. If part of a Deployment, a new one is automatically created 

Usage: Used to force a restart or clear a stuck "Terminating" pod 



3. Deployment Commands


   kubectl create deployment <name> --image=<image>

Explanation: Quickly launches an application with a managed Deployment
   kubectl get deployment

Explanation: Lists deployments, showing how many replicas are desired vs. ready and available

    kubectl describe deployment <name>

Explanation: Shows rollout strategy, replica counts, and event history for the deployment 

   kubectl scale deployment <name> --replicas=<number>

Explanation: Manually increases or decreases the number of running pods 

   kubectl rollout restart deployment <name>

Explanation: Triggers a rolling restart of all pods to pick up new configurations without downtime 

   kubectl rollout status deployment <name>

Explanation: Monitors the progress of an update to see if it succeeds or gets stuck 

    kubectl create deployment <name> --image=<image> -o yaml

Explanation: Displays the deployment manifest in YAML format instead of creating it immediately

     kubectl ... --dry-run=client -o yaml

Explanation: Validates the command and generates the YAML manifest locally without affecting the cluster 

      kubectl ... --dry-run=client -o yaml > file.yaml

Explanation: Saves the generated manifest into a file for version control or manual editing 


4. Service & Networking Commands

    kubectl get service

Explanation: Lists services with their Type, ClusterIP, External IP, and Port mappings 

    kubectl describe service <name>

Explanation: Detailed view showing which Pods the service is actually targeting (Endpoints) 

     kubectl expose pod <pod-name> --port=<port>

Explanation: Creates a Service to make a single pod accessible within the cluster 

     kubectl delete service <name>

Explanation: Removes the service but does not delete the pods associated with it 

     kubectl port-forward <pod-name> <local-port>:<remote-port>

Explanation: Forwards a port from your local machine to a pod in the cluster 

Usage: Allows you to access a private internal application via localhost for testing ].