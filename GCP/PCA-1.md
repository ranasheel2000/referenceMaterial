Q1. In which cloud operating model is a customer responsible for maintaining the Operating System?
A. CaaS
B. PaaS
C. IaaS
D. SaaS

Correct Answer: C. IaaS
Explanation: In Infrastructure as a Service, customers manage the operating system, applications and configurations.

Q2. If a cloud customer wants a fully operational environment with very little maintenance or administration necessary, which cloud service model would probably be best?
A. IaaS
B. PaaS
C. SaaS
D. Hybrid

Correct Answer: C. SaaS
Explanation: Software as a Service provides ready-to-use applications managed by the provider.

Q3. What are examples of global GCP resources? (Choose two)
A. Global Persistent Disks
B. Subnets
C. Some Load Balancers
D. Cloud SQL
E. Global GCS Buckets
F. VPCs
G. Anthos GKE Clusters

Correct Answers: C. Some Load Balancers and F. VPCs
Explanation: VPC networks are global resources. Certain load balancers are also global.

Q4. What are examples of regional GCP resources? (Choose three)
A. GCE Instances
B. IP Address
C. All Persistent Disks
D. Regional Persistent Disks
E. Regional MIGs
F. Zonal GKE clusters

Correct Answers: B. Regional IP Address, D. Regional Persistent Disks and E. Regional MIGs
Explanation: Regional resources are associated with a particular Google Cloud region.

Q5. A Virtual Private Cloud subnet is?
A. Multi-regional
B. Global
C. Regional
D. Zonal

Correct Answer: C. Regional
Explanation: VPC networks are global, but their subnets are regional.

Q6. In Google Cloud, what is the minimum number of IPs that a VM can have?
A. One: Only an internal IP address
B. Two: One internal and one external IP address
C. No IP address is required
D. Three: One internal, one external and one alias IP address

Correct Answer: A. One: Only an internal IP address
Explanation: A VM can operate with an internal IP address only. An external IP is optional.

Q7. You would like to deploy a GCE instance with a GPU attached in your local region, but Cloud Console says this option is not available. How do you deploy such a VM?

A. Use gcloud compute instances create
B. Contact GCP support to enable GPUs
C. Choose another zone or region
D. Purchase a commitment first

Correct Answer: C. Choose another zone or region

Explanation: GPU availability depends on the machine type, zone and region.

Q8. A customer has some non-productive GCE instances that will not be needed for the foreseeable future. What actions would you make to stop billing for instances and attached disks, without losing data kept on PDs?

A. Stop the VMs until needed again
B. Delete VMs with PDs and rebuild them
C. Stop VMs, make snapshots from PDs, and delete both VMs and PDs
D. Use gcloud compute freeze

Correct Answer: C. Stop VMs, snapshot disks, and delete VMs and disks

Explanation: Stopping VMs stops their compute charges, but attached persistent disks continue to incur charges. Snapshots preserve the data at a lower storage cost.

Q9. As part of your backup plan, you want to restore Compute Engine instances using snapshots. How would you do it using the fewest steps possible?

A. Export snapshots to Cloud Storage and create disks and images
B. Export snapshots and create images
C. Use snapshots to create replacement disks, then create instances
D. Use snapshots to create replacement instances directly

Correct Answer: C. Use snapshots to create replacement disks, then create instances

Explanation: A snapshot can create a new persistent disk, which can then be attached to a new VM.

Q10. How would you design a GCE-based system that is latency-sensitive and should be resilient up to and including a single GCP zone?

A. Multiple VMs in the same zone
B. Multiple VMs in separate zones in the same region
C. Multiple VMs in separate regions
D. Single VM with snapshots

Correct Answer: B. Multiple VMs in separate zones in the same region

Explanation: Regional redundancy protects against zonal failures while maintaining low regional latency.

Q11. You notice I/O throughput problems on an n2-standard-2 machine. You increased its SSD size from 500 GB to 1 TB, but it did not help. What can you do to quickly address this issue?

A. Add an Extreme SSD disk
B. Resize the instance to n2-standard-8
C. Change processing from smaller to larger file sizes
D. Check if the boot disk is too small

Correct Answer: B. Resize the instance to n2-standard-8

Explanation: Compute Engine disk throughput can be limited by VM machine type and vCPU capacity, not just disk size.

Q12. What are your options to automatically deploy a GCE instance that already contains specific software and configuration? (Choose three)

A. Create a custom OS image
B. Deploy a public OS image and configure it using SSH and a script
C. Use startup scripts
D. Use a Google Cloud Marketplace solution

Correct Answers: A, C and D

Explanation: Custom images, startup scripts and Marketplace solutions support repeatable deployments. Manual SSH configuration is not the preferred automated approach.

Q13. How many network interfaces does a GCE instance have?

A. Only one
B. One if internal IP only, two if internal and external IP
C. Depends on NIC_NUMBER metadata
D. One, unless deployed in multiple VPCs

Correct Answer: D. One, unless deployed in multiple VPCs

Explanation: A VM can have multiple NICs connected to different VPC networks, subject to machine-type limitations. An external IP does not require another NIC.

Q14. How can you optimize infrastructure costs for your VMs? (Choose five)

A. Use Committed Use Discounts
B. Automate shutdowns and startups
C. Follow VM sizing recommendations
D. Limit licensed users
E. Use Preemptible Instances
F. Deploy VMs in cheaper regions

Correct Answers: A, B, C, E and F

Explanation: Discounts, scheduling, rightsizing, Spot VMs and regional price comparisons can reduce VM costs.

Q15. Which detects unresponsive VM instances at the application level through user-configured health checks and automatically recreates failing VMs?

A. Autohealing
B. Autoscaling
C. Load balancing
D. MIG

Correct Answer: A. Autohealing

Explanation: Autohealing uses health checks to recreate unhealthy instances in a Managed Instance Group.

Q16. In which service can you put code inside a servlet, deploy it to App Engine, and schedule a cron task queue to execute a pipeline periodically?

A. Dataflow
B. Dataproc
C. Database
D. Compute Engine

Correct Answer: None of the listed options is correct.

Explanation: The intended service is App Engine, which is missing from the choices. App Engine supports servlet-based applications and scheduled cron jobs.

Q17. Cymbal Superstore needs a machine type for AAA gaming, EDA and HPC with high performance from regular CPUs. Which is the best fit?

A. Cost-Optimized (E2)
B. General Purpose (N2 and N2D)
C. Compute-Optimized (C2, C2D)
D. Accelerator-Optimized (A2)

Correct Answer: C. Compute-Optimized (C2, C2D)

Explanation: Compute-optimized machine families are designed for demanding CPU-intensive workloads.

Q18. In which MIG state does each server retain information about its client sessions, such as application state or shopping cart content?

A. Stateful
B. Stateless

Correct Answer: A. Stateful

Explanation: Stateful MIGs preserve instance-specific data and configuration.

Q19. Due to compliance regulations, Cymbal Superstore wants dedicated hardware for deploying VMs in GCP. Which option fulfills this requirement?

A. Sole-Tenant Nodes
B. Spot VMs
C. Persistent Disks
D. Regular VMs

Correct Answer: A. Sole-Tenant Nodes

Explanation: Sole-tenant nodes provide dedicated physical hardware for VM workloads.

Q20. This disk is high-performance and redundant network storage. Each volume is striped across hundreds of physical disks.

A. Persistent Disk
B. Hyperdisk
C. Local SSD
D. All of the mentioned

Correct Answer: A. Persistent Disk

Explanation: Persistent Disk is network-attached block storage. Hyperdisk is another high-performance network block-storage offering, so the wording is not sufficiently precise to distinguish them in every context.

Q21. Which Compute Engine resource stores configuration, metadata, permissions and data from multiple disks of a VM instance?

A. Machine image
B. Persistent disk snapshot
C. Custom image
D. Instance template

Correct Answer: A. Machine image

Explanation: A machine image captures VM configuration, metadata, permissions and multiple attached disks for backup and cloning scenarios.

Q22. Which set of MIG should be created to distribute VMs across multiple zones in a region and protect against zonal failure?

A. Regional MIG
B. Zonal MIG
C. MIG with multiple machine types
D. Stateful MIG

Correct Answer: A. Regional MIG

Explanation: Regional MIGs distribute instances across multiple zones within one region.

Q23. What is the most efficient way to provision Ops Agent across multiple existing VM instances?

A. Create a MIG policy
B. Manually SSH into each instance
C. Wait for default monitoring to upgrade
D. Enable Cloud Trace API

Correct Answer: None of the options is fully correct.

Explanation: Use VM Manager OS policies or a suitable fleet-wide configuration management method to install and configure Ops Agent across existing VMs. A MIG policy does not automatically manage arbitrary existing instances.

Q24. You need to export logs from a specific VPC network to BigQuery for long-term security analysis. Which Cloud Logging component should you configure?

A. Log-based Metric
B. Log Router Sink
C. Uptime Check
D. Monitoring Dashboard

Correct Answer: B. Log Router Sink

Explanation: Log Router sinks route matching log entries to destinations such as BigQuery.

Q25. Which Cloud Asset Inventory configuration allows automatic export of asset changes to BigQuery in real time?

A. Cloud Asset Feed to Pub/Sub and BigQuery subscription
B. Scheduled ExportAssets job
C. Log Router sink
D. Cloud Asset Feed with BigQuery destination

Correct Answer: A. Cloud Asset Feed to Pub/Sub, followed by BigQuery ingestion

Explanation: Cloud Asset Feeds publish asset changes to supported destinations such as Pub/Sub. A subscriber or processing pipeline is needed to ingest them into BigQuery.

Q26. How does Gemini Cloud Assist primarily integrate with Cloud Asset Inventory to provide resource insights?

A. Replace Cloud Asset Inventory API
B. Automatically delete insecure resources
C. Manually upload CSV exports
D. Analyze indexed metadata and relationships to provide natural-language insights and SQL-based search queries

Correct Answer: D

Explanation: Asset metadata and relationships provide context for resource discovery and analysis.

Q27. A security auditor needs a point-in-time snapshot of every resource, IAM policy and VPC firewall rule. Which Cloud Asset Inventory action is best?

A. Enable Cloud Audit Logs
B. Use Console search
C. Create a real-time Cloud Asset Feed
D. Export asset metadata to Cloud Storage

Correct Answer: D. Export asset metadata to Cloud Storage

Explanation: A Cloud Asset Inventory export provides a point-in-time inventory of supported asset types and metadata.

Q28. How can Gemini Cloud Assist help troubleshoot a Compute Engine instance that cannot reach an external API?

A. Analyze VM configuration and suggest gcloud commands or Console steps
B. Replace VPC Flow Logs
C. Rewrite application code
D. Automatically provision a new VPC

Correct Answer: A

Explanation: Gemini can assist with investigating firewall rules, routes and network configuration.

Q29. Which Observability tool should you use to alert when CPU usage exceeds 80% for more than five minutes?

A. Cloud Debugger
B. Cloud Logging
C. Cloud Trace
D. Cloud Monitoring

Correct Answer: D. Cloud Monitoring

Explanation: Cloud Monitoring supports metrics-based alerting policies.

**Q30. What is the default behavior for Cloud Logging Default and Required buckets?
A. Require Monitoring Agent
B. Require Premium tier
C. Must be manually provisioned
D. Automatically created and begin ingesting logs

Correct Answer: D

Explanation: Google Cloud automatically provisions the default logging buckets for projects.

Q31. How are the _Default and _Required log buckets provisioned?

A. After the first VM is deployed
B. After manually enabling Logging API
C. Automatically by Google Cloud when the project is created
D. Must be manually created

Correct Answer: C

Explanation: These buckets are automatically provisioned as part of project logging setup.

Q32. What is required to collect system-level metrics such as disk I/O and network traffic from a Compute Engine VM?

A. Enable Cloud Trace API
B. Install and configure Ops Agent
C. Configure VPC Flow Logs
D. Link BigQuery dataset

Correct Answer: B. Install and configure Ops Agent

Explanation: Ops Agent collects VM system metrics and logs.

Q33. A GKE application has both fault-tolerant and critical workloads. How should you configure the cluster to optimize costs?

A. One standard node pool and label fault-tolerant deployments
B. One Spot node pool and label critical deployments
C. Both Spot and standard pools, with critical workloads on Spot
D. Both Spot and standard pools, with critical workloads on standard and fault-tolerant workloads on Spot

Correct Answer: D

Explanation: Critical workloads should run on standard VMs. Interruptible workloads can use Spot VMs.

Q34. A monthly batch job takes 30 hours, can run offline and must restart from the beginning if interrupted. What is the lowest-cost migration option?

A. Compute Engine Preemptible VM
B. GKE with Preemptible nodes
C. Regular Compute Engine VM
D. MIG with autoscaling based on CPU

Correct Answer: A. Compute Engine Spot VM (formerly Preemptible VM)

Explanation: Spot VMs are suitable for fault-tolerant batch jobs that can tolerate interruption and restart.


