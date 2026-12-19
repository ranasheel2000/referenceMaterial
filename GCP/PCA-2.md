
WEEK 3 – STORAGE, NETWORKING, IAM AND GKE

Q1. You are developing a migration plan to move your organization's infrastructure from on-premises to Google Cloud. You want to understand and manage costs effectively once the migration is complete. Which strategies should be included in the migration plan? (Choose Two)

A. Enable Backup and DR Service.
B. Configure labels and tags for the resources provisioned in Google Cloud.
C. Create a Cloud Scheduler job to export billing data to Cloud SQL.
D. Create service alerts using Cloud Monitoring.
E. Adopt infrastructure as code (IaC) for the cloud resources.

Correct Answers: B and E

Explanation: Labels and tags help organize and allocate costs. Infrastructure as Code improves consistency, automation and resource management.

Q2. In Cloud Storage, how would you store data to be accessed not more than once a month and not needed after five years?

A. Nearline class, lifecycle policy change to Coldline after 5 years.
B. Standard Storage class, lifecycle policy change to Coldline after 5 years.
C. Nearline class, lifecycle policy to delete after 5 years.
D. Standard Storage class, lifecycle policy to delete after 5 years.

Correct Answer: C. Nearline class, lifecycle policy to delete after 5 years.

Explanation: Nearline is suitable for data accessed approximately once a month. A lifecycle rule can automatically delete objects after five years.

Q3. Which service is best for a multi-petabyte database for analysts that only know SQL? The database must be available 24 x 7.

A. BigQuery
B. Firebase
C. Cloud Storage
D. Cloud SQL

Correct Answer: A. BigQuery

Explanation: BigQuery is a fully managed, highly scalable data warehouse that supports SQL analytics on massive datasets.

Q4. Which Cloud IAM roles would you assign for security auditors requiring visibility across all projects?

A. Org viewer, project owner
B. Org admin, project browser
C. Org viewer, project viewer
D. Project owner, network admin

Correct Answer: C. Org viewer, project viewer

Explanation: Organization Viewer provides organization-level visibility, while Project Viewer provides read-only access to project resources.

Q5. What is the cheapest per-byte storage offered by Google Cloud?

A. Cloud Bigtable
B. Cloud Firestore
C. Cloud SQL
D. Cloud Storage

Correct Answer: D. Cloud Storage

Explanation: Cloud Storage offers economical object storage, especially for large volumes of data.

Q6. Regulations require encrypting data at rest. Which Google Cloud services can be used?

A. Any of the managed databases except BigQuery.
B. Any GCP storage service.
C. Any of the managed databases.
D. Any GCP storage service except Cloud Filestore.

Correct Answer: B. Any GCP storage service

Explanation: Google Cloud storage services support encryption at rest by default, including Cloud Storage, Persistent Disk and Filestore.

Q7. Which storage class should be used to save logs for forensics, which will be accessed at most once a quarter?

A. Nearline
B. Standard
C. Coldline
D. Archive

Correct Answer: C. Coldline

Explanation: Coldline is designed for data accessed infrequently, approximately once every 90 days.

Q8. What is the Operations Suite tool to see the latency of requests for a web application in App Engine?

A. Profiler
B. Error Reporting
C. Debugger
D. Trace

Correct Answer: D. Trace

Explanation: Cloud Trace collects and analyzes request latency and distributed tracing information.

Q9. How do you arrange a low-cost, one-way and one-time migration of a 100-TB file server to Google Cloud? Data will be frequently accessed from a single region.

A. Use Transfer Appliance. Transfer to a Cloud Storage Standard bucket.
B. Use Transfer Appliance. Transfer to a Cloud Storage Nearline bucket.
C. Use Storage Transfer Service. Transfer to a Cloud Storage Standard bucket.
D. Use Storage Transfer Service. Transfer to a Cloud Storage Coldline bucket.

Correct Answer: A. Use Transfer Appliance and Cloud Storage Standard.

Explanation: Transfer Appliance is suitable for very large offline data migrations. Standard storage is appropriate for frequently accessed data.

Q10. A customer would like to arrange regular backups of multi-TB databases from another cloud to Google Cloud, including monthly DR drills. What services should be used?

A. Use Transfer Appliance. Transfer to Cloud Storage Nearline bucket.
B. Use Transfer Appliance. Transfer to Cloud Storage Coldline bucket.
C. Use Storage Transfer Service. Transfer to Cloud Storage Nearline bucket.
D. Use Storage Transfer Service. Transfer to Cloud Storage Coldline bucket.

Correct Answer: C. Storage Transfer Service with Nearline Storage.

Explanation: Storage Transfer Service supports recurring transfers. Nearline is suitable for backup data that is accessed periodically. Actual database backup consistency and DR procedures require additional planning.

Q11. You defined a retention policy on a Cloud Storage bucket and executed gsutil retention lock gs://BUCKET_NAME. You now need to modify objects that have not expired yet and get an error. How do you resolve it?

A. Manually remove the lock and update the policy.
B. Contact GCP support to remove the lock.
C. You cannot remove the object until it fulfills the expiration policy.
D. Use the --force parameter when executing gsutil rm.

Correct Answer: C. You cannot remove the object until it fulfills the expiration policy.

Explanation: A locked retention policy is permanent. Objects protected by the policy cannot be deleted or modified in violation of the retention period.

Q12. You need to launch a fleet of Compute Engine instances for an interruptible batch processing job. You want to minimize costs. Which availability policy should you configure?

A. Set the instance to Sole-Tenant node affinity.
B. Disable Automatic Restart and set the VM to Terminate on host maintenance.
C. Set the provisioning model to Spot and the termination action to Delete.
D. Enable High Availability and set On-host maintenance to Terminate.

Correct Answer: C. Set the provisioning model to Spot and the termination action to Delete.

Explanation: Spot VMs provide discounted compute capacity for workloads that can tolerate interruption.

Q13. Your security team requires all SSH access to VM instances to be managed through IAM roles rather than manual metadata-based SSH keys. What is the most effective way to implement this across your project?

A. Block project-wide SSH keys and enable OS Login at the project metadata level.
B. Generate a new SSH key pair for every developer and upload them individually.
C. Use gcloud compute ssh without additional configuration.
D. Configure a VPC Firewall rule to allow port 22 from specific IP addresses.

Correct Answer: A. Block project-wide SSH keys and enable OS Login at the project metadata level.

Explanation: OS Login integrates SSH access with IAM. Disabling project-wide SSH keys prevents unmanaged metadata-based key access.

Q14. You want to automate security patches for a group of Linux VMs running on Compute Engine. Which component of VM Manager should you use to schedule and monitor these updates?

A. Instance Groups Auto-healing
B. Patch Management (Patch Deployments)
C. OS Policy Assignment
D. OS Inventory Management

Correct Answer: B. Patch Management (Patch Deployments)

Explanation: Patch Deployments schedule and monitor operating system patch jobs.

Q15. You have a Docker image stored in Artifact Registry and need to deploy it as a scalable web service on an existing GKE cluster. Which kubectl command and resource type is the standard way to ensure a specific number of replicas are always running?

A. kubectl apply -f [FILENAME].yaml where the file defines a Deployment resource.
B. kubectl create configmap [NAME] --from-file=[IMAGE_URL]
C. kubectl run [NAME] --image=[IMAGE_URL]
D. kubectl expose deployment [NAME] --port=80 --type=LoadBalancer

Correct Answer: A. kubectl apply -f [FILENAME].yaml

Explanation: A Kubernetes Deployment maintains the desired number of application replicas and manages rolling updates.

Q16. You are configuring a Compute Engine instance and need to ensure it automatically restarts if the underlying hardware fails, but remains terminated if the OS itself initiates a shutdown. Which setting should you adjust?

A. Set Preemptibility to On.
B. Set Automatic Restart to Off.
C. Set Automatic Restart to On and On-host maintenance to Migrate.
D. Enable Confidential Computing.

Correct Answer: C. Automatic Restart On and On-host maintenance Migrate.

Explanation: Automatic Restart allows recovery after certain host failures. Guest-initiated shutdowns do not automatically trigger a restart.

Q17. A developer needs access to a VM that has OS Login enabled. You have already granted them roles/compute.osLogin. What additional step is required if the VM uses a service account for its identity?

A. No additional steps are needed.
B. Manually add the developer's public SSH key to VM metadata.
C. Grant roles/owner at project level.
D. Grant roles/iam.serviceAccountUser on the service account associated with the VM.

Correct Answer: D. Grant roles/iam.serviceAccountUser on the service account.

Explanation: The developer needs permission to use the VM's attached service account in addition to OS Login permissions.

Q18. Your company is moving from a legacy network to Google Cloud. You need to create a VPC that allows full control over subnet IP ranges and regions. Which VPC type and configuration should you use?

A. Custom mode VPC with manually defined subnets.
B. Default VPC with all firewall rules deleted.
C. Shared VPC hosted in a service project.
D. Auto mode VPC with default subnets.

Correct Answer: A. Custom mode VPC with manually defined subnets.

Explanation: Custom mode VPCs allow administrators to define subnet ranges and choose the regions in which subnets are created.

Q19. You need to allow traffic from specific web servers to a database server. Instead of IP addresses, which attribute should you use for Target and Source in a Cloud NGFW policy?

A. Network Tags
B. VPC Subnet Ranges
C. Service Accounts
D. Instance Names

Correct Answer: C. Service Accounts

Explanation: Service accounts provide identity-based targeting for supported firewall policies, avoiding dependence on changing IP addresses.

Q20. Your organization requires a dedicated physical connection between its on-premises data center and Google Cloud for high-volume data transfer with low latency. Which connectivity solution should you implement?

A. Dedicated Interconnect
B. VPC Network Peering
C. Carrier Peering
D. Cloud VPN (HA VPN)

Correct Answer: A. Dedicated Interconnect

Explanation: Dedicated Interconnect provides a direct physical connection between the on-premises network and Google's network.

Q21. You are deploying a global web application that requires SSL termination and needs to route traffic to the closest available region to minimize latency. Which load balancer should you choose?

A. Global External Application Load Balancer
B. External Network Passthrough Load Balancer
C. Regional Internal Proxy Load Balancer
D. Regional External Application Load Balancer

Correct Answer: A. Global External Application Load Balancer

Explanation: It supports global HTTP(S) traffic distribution and SSL/TLS termination.

Q22. You are cost-optimizing a development environment. Your instances do not require high-performance global routing and only need to send traffic to the internet. Which Network Service Tier should you select?

A. Premium Tier
B. Standard Tier
C. VPC Service Controls Tier
D. Global Tier

Correct Answer: B. Standard Tier

Explanation: Standard Tier uses Google's network closer to the region of origin and can reduce networking costs.

Q23. A security policy requires that all egress traffic from a specific subnet to the internet must be blocked, except traffic going to a specific external update server on port 443. How should you configure Cloud NGFW egress rules?

A. Delete all ingress rules.
B. Create a priority 1000 Allow rule for port 443 and rely on implied allow egress.
C. Create a priority 100 Allow rule for port 443 to the specific IP and a priority 2000 Deny rule for all egress to 0.0.0.0/0.
D. Change the subnet to Private Google Access only.

Correct Answer: C. Allow specific HTTPS traffic and deny all other egress traffic.

Explanation: Firewall rules with lower numerical priority values take precedence. The specific allow rule must be evaluated before the broad deny rule.

Q24. You are launching a Compute Engine instance for a fault-tolerant batch processing job. You want to minimize costs. Which availability policy should you use?

A. Sole-Tenant Nodes
B. Spot (or Preemptible) instances
C. Instances with Automatic Restart disabled
D. On-demand instances with On-host Maintenance set to Migrate

Correct Answer: B. Spot (or Preemptible) instances.

Explanation: Spot instances are discounted and appropriate for interruptible workloads.

Q25. You want to manage SSH access to your project's VM instances using IAM roles instead of manually managing individual SSH keys. Which feature should you enable?

A. OS Login
B. Project-wide SSH Keys
C. Identity-Aware Proxy (IAP)
D. Shielded VMs

Correct Answer: A. OS Login

Explanation: OS Login connects SSH authentication and authorization to Google Cloud IAM.

Q26. You need to ensure a fleet of Windows and Linux VMs have the latest security patches applied automatically. Which Google Cloud service should you configure?

A. Artifact Registry
B. Cloud Logging
C. Compute Engine Autoscaler
D. VM Manager

Correct Answer: D. VM Manager

Explanation: VM Manager supports patch management, OS inventory and OS policy management.

Q27. Which Google Cloud CLI command retrieves credentials for a GKE cluster so that you can use kubectl to deploy your application?

A. gcloud container clusters get-credentials [CLUSTER_NAME]
B. gcloud compute instances add-metadata [INSTANCE_NAME]
C. kubectl config set-cluster [CLUSTER_NAME]
D. gcloud auth login

Correct Answer: A. gcloud container clusters get-credentials [CLUSTER_NAME]

Explanation: This command updates the local kubeconfig file with the cluster connection details and credentials.

Q28. You have a Docker image stored in Artifact Registry and want to deploy it to a GKE cluster. Which Kubernetes object should you create to define the desired state of your application, including the number of replicas?

A. Pod
B. ConfigMap
C. Deployment
D. Service

Correct Answer: C. Deployment

Explanation: A Deployment manages ReplicaSets and ensures the desired number of Pods are running.

Q29. A team member needs to SSH into a VM where OS Login is enabled. They have the compute.osLogin IAM role. What is the final step they must take to connect?

A. Request the root password.
B. Simply run gcloud compute ssh [INSTANCE_NAME].
C. Disable the firewall rule for port 22.
D. Manually generate an SSH key pair and upload it to VM metadata.

Correct Answer: B. Simply run gcloud compute ssh [INSTANCE_NAME].

Explanation: The gcloud command handles SSH key generation and OS Login integration. Network access and other prerequisites must also be satisfied.

