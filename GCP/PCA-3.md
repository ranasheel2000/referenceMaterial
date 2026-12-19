WEEK 4 – DATABASES, KUBERNETES, OBSERVABILITY AND GENERATIVE AI

Q1. What is a NoSQL feature that is not available in relational databases?

A. Fixed schemas
B. Flexible schemas
C. ACID transactions
D. Indexes

Correct Answer: B. Flexible schemas

Explanation: NoSQL databases commonly support flexible schemas, allowing records to have different structures.

Q2. Which product provides a managed Hadoop cluster?

A. Cloud Pub/Sub
B. BigQuery
C. Cloud Dataproc
D. Cloud Dataflow

Correct Answer: C. Cloud Dataproc

Explanation: Dataproc is a managed service for running Apache Hadoop, Spark and related open-source data processing frameworks.

Q3. An existing application uses WebSockets. To help migrate the application to cloud you should:

A. Review WebSocket encryption requirements with the security team.
B. Redesign the application to use distributed sessions instead of WebSockets.
C. Do nothing to the application. HTTP(S) load balancing natively supports WebSocket proxying.
D. Redesign the application to use HTTP streaming.

Correct Answer: C. Do nothing to the application. HTTP(S) load balancing natively supports WebSocket proxying.

Explanation: Google Cloud HTTP(S) Load Balancers support WebSocket connections without requiring application redesign.

Q4. The security team has locked out SSH access to production VMs. How can operations still manage the VMs without being able to SSH into those machines?

A. Configure a VPN to allow SSH access to VMs.
B. Develop a Cloud API application for all operations actions.
C. Develop an application that grants temporary SSH access.
D. Grant operations team appropriate IAM roles to manage VMs with gcloud commands.

Correct Answer: D. Grant operations team appropriate IAM roles to manage VMs with gcloud commands.

Explanation: Many VM management operations can be performed through Google Cloud APIs and gcloud commands without SSH access.

Q5. Which storage service provides a globally consistent, horizontally scalable RDBMS?

A. Cloud Firestore
B. Cloud Bigtable
C. Cloud Spanner
D. BigQuery

Correct Answer: C. Cloud Spanner

Explanation: Cloud Spanner is a globally distributed relational database with strong consistency and horizontal scalability.

Q6. A customer wants to migrate to GCP but still maintain investment in an existing Apache Spark code data pipeline. What service should they choose?

A. BigQuery
B. Dataflow
C. Dataproc
D. Dataprep

Correct Answer: C. Dataproc

Explanation: Dataproc supports Apache Spark, allowing existing Spark workloads and code to be migrated with minimal changes.

Q7. Which option will give the best network performance for a virtual machine with 2 vCPUs and 8 GB memory on the default VPC?

A. Assign 16 vCPUs.
B. Assign 32 GB Memory.
C. Assign 4 Network Interfaces.
D. Assign a Custom Machine Type.

Correct Answer: A. Assign 16 vCPUs.

Explanation: The intended concept is that network bandwidth is influenced by the number of vCPUs. More vCPUs generally provide higher network throughput. Note that this is a simplified question: the exact bandwidth depends on the machine family and configuration.

Q8. A client is using Cloud SQL database to serve infrequently changing lookup tables. Applications do not modify the tables. As they expand into other geographic regions, they want to ensure good performance. What do you recommend?

A. Migrate to Cloud Spanner.
B. Read replicas.
C. Instance high availability configuration.
D. Replicate from an external server.

Correct Answer: B. Read replicas.

Explanation: Read replicas distribute read traffic and can improve performance for geographically distributed applications.

Q9. You need a private 1 Gbps connection between your GCP project and an on-premises datacenter. The optimal choice from a cost perspective is:

A. Cloud VPN
B. Partner Interconnect
C. Direct Interconnect
D. Hybrid Interconnect

Correct Answer: B. Partner Interconnect

Explanation: Partner Interconnect provides private connectivity through a supported service provider and can be suitable for lower bandwidth requirements.

Q10. You are deploying a workload to a GKE cluster and need to pull a private Docker image from Artifact Registry. The cluster uses the default Compute Engine service account. What is the most efficient way to grant the cluster access to the registry?

A. Change Artifact Registry permission to Public.
B. Grant the Artifact Registry Reader role to the GKE node's service account.
C. Create an Image Pull Secret using your username and password.
D. Enable GKE Image Streaming, which bypasses IAM checks.

Correct Answer: B. Grant the Artifact Registry Reader role to the GKE node's service account.

Explanation: The node service account needs permission to read images from Artifact Registry. The appropriate role is roles/artifactregistry.reader.

Q11. A Cloud Run application experiences cold starts that are unacceptable for your users. You want to ensure at least 2 instances are always running and ready to handle traffic. Which setting should you configure?

A. Set maximum instances to 2.
B. Set minimum instances (min-instances) to 2.
C. Increase the CPU limit of the container.
D. Change ingress setting to Internal.

Correct Answer: B. Set minimum instances to 2.

Explanation: Minimum instances keep a specified number of instances available, reducing cold-start delays.

Q12. You manage 50 Cloud SQL instances and 10 AlloyDB clusters across multiple projects. You need a single pane of glass to view security vulnerabilities and performance health across the entire database fleet. Which tool should you use?

A. Cloud Asset Inventory
B. Database Center
C. Cloud Spanner Dashboard
D. Compute Engine VM Manager

Correct Answer: B. Database Center

Explanation: Database Center provides centralized database fleet management, health monitoring and security insights.

Q13. You need to collect both system-level metrics (CPU/RAM) and third-party application logs (Nginx) from a Compute Engine instance. What is the recommended agent to install?

A. The Ops Agent
B. Legacy Stackdriver Logging Agent
C. Anthos Service Mesh agent
D. Cloud Trace Agent

Correct Answer: A. The Ops Agent

Explanation: Ops Agent collects system metrics and application logs from Compute Engine VMs.

Q14. You have an existing Prometheus setup for Kubernetes workloads and want to migrate to a managed solution in Google Cloud without changing your PromQL queries. What should you deploy?

A. Google Cloud Managed Service for Prometheus
B. BigQuery Omni
C. Cloud Debugger
D. Cloud Logging

Correct Answer: A. Google Cloud Managed Service for Prometheus

Explanation: Managed Service for Prometheus supports Prometheus-compatible monitoring and PromQL.

Q15. You are viewing a spike in error rates on a Monitoring dashboard and need help identifying the root cause. How can Gemini Cloud Assist help?

A. It will rewrite your application code and redeploy it to GKE.
B. It will automatically delete failing resources.
C. It can summarize log entries related to the spike and suggest possible remediation steps in natural language.
D. It provides a physical hardware report of the data center hosting your VM.

Correct Answer: C. Summarize log entries and suggest remediation steps.

Explanation: Gemini Cloud Assist can analyze relevant operational information and provide troubleshooting guidance.

Q16. When configuring the Ops Agent on a Linux VM, where do you define the specific log files the agent should monitor and the metrics it should collect?

A. In Google Cloud Console under VM Metadata.
B. In a YAML configuration file located at /etc/google-cloud-ops-agent/config.yaml.
C. By sending an API request to the Cloud Trace endpoint.
D. In GKE Cluster settings under Workload Identity.

Correct Answer: B. /etc/google-cloud-ops-agent/config.yaml

Explanation: The Ops Agent uses this YAML configuration file to define logging and metrics collection pipelines.

Q17. To enable Managed Service for Prometheus on a GKE cluster using managed collection, what is the simplest action to take?

A. Copy all metrics to a BigQuery table using a CronJob.
B. Deploy the Ops Agent to every GKE node manually.
C. Install a custom Prometheus server and Grafana using Helm charts.
D. Enable the Managed Service for Prometheus feature via GKE cluster configuration.

Correct Answer: D. Enable Managed Service for Prometheus in GKE configuration.

Explanation: Managed collection reduces operational overhead by handling metric collection through Google-managed components.

Q18. You want to limit a Cloud Run service so it never scales beyond 10 instances to prevent it from overwhelming your backend database. Which setting is appropriate?

A. VPC Connector throughput
B. CPU Allocation
C. Max instances (max-instances)
D. Concurrency limit

Correct Answer: C. Max instances (max-instances)

Explanation: Maximum instances sets the upper limit on the number of instances Cloud Run can create.

Q19. In Database Center, you see a Security recommendation suggesting several Cloud SQL instances have overly permissive authorized networks. What is the most integrated way to investigate how to fix this using AI?

A. Submit a support ticket to Google Cloud security team.
B. Use Gemini Cloud Assist directly in Database Center or SQL console to ask for remediation steps.
C. Download logs and run a Python script.
D. Restart database instances to reset firewall rules.

Correct Answer: B. Use Gemini Cloud Assist directly in Database Center or SQL console.

Explanation: Gemini Cloud Assist can provide contextual recommendations and remediation guidance.

Q20. You need to allow a GKE cluster in Project A to pull container images from an Artifact Registry repository in Project B. Which IAM role should you grant to the GKE node's service account?

A. roles/container.admin
B. roles/storage.objectViewer
C. roles/artifactregistry.reader
D. roles/artifactregistry.writer

Correct Answer: C. roles/artifactregistry.reader

Explanation: Grant this role on the repository in Project B to the service account used by the GKE nodes.

Q21. You are configuring a Cloud Run service and want to ensure there is always at least one instance ready to handle requests to avoid cold starts. Which setting should you adjust?

A. Concurrency
B. Min instances
C. CPU allocation
D. Max instances

Correct Answer: B. Min instances

Explanation: Minimum instances maintain a specified number of instances to reduce cold starts.

Q22. Your organization has hundreds of Cloud SQL instances across multiple projects. You need a centralized view to monitor the health, security posture and compliance of the entire fleet. Which tool should you use?

A. Database Center
B. Cloud Logging
C. Compute Engine Dashboard
D. Metrics Explorer

Correct Answer: A. Database Center

Explanation: Database Center provides a centralized view of database fleet health and security.

Q23. You want to collect both system logs and performance metrics from a Linux Compute Engine instance. What is the recommended way to achieve this using the Ops Agent?

A. Configure a Log Sink to export serial port output directly to Cloud Monitoring.
B. Install the Legacy Logging agent and Legacy Monitoring agent separately.
C. Install the Ops Agent and use the default configuration file to capture standard telemetry.
D. Enable the Cloud Trace API on the instance.

Correct Answer: C. Install the Ops Agent and use the default configuration file.

Explanation: The Ops Agent provides unified collection of system logs and metrics.

Q24. You are using Google Cloud Managed Service for Prometheus to monitor a GKE cluster. How should you deploy the collection mechanism to minimize management overhead?

A. Enable managed collection in the GKE cluster configuration.
B. Use a Cloud Function to scrape metrics and write them to BigQuery.
C. Deploy a Sidecar container to every pod.
D. Manually install and manage a standalone Prometheus server on a VM.

Correct Answer: A. Enable managed collection in GKE configuration.

Explanation: Managed collection reduces the need to maintain Prometheus infrastructure yourself.

Q25. Generative AI is capable of solving different classes of problems. Which capability involves bringing thoughts and visions to life, with use cases like generating images from text?

A. AUTOMATE
B. SUMMARIZE
C. CREATE
D. DISCOVER

Correct Answer: C. CREATE

Explanation: CREATE refers to generating new content, including text, images, audio and video.

Q26. Within Google's Unified AI technology stack, which layer provides Multimodal Analytics, AI Insights and Data Science tools?

A. Infrastructure
B. Data Platform
C. Platform
D. Applications

Correct Answer: C. Platform

Explanation: The Platform layer provides AI development, analytics and related capabilities.

Q27. Which specific persona in Google's technology stack is listed as utilizing Agent Studio?

A. Everyone
B. Analysts, creatives, knowledge workers
C. Power users, developers, practitioners
D. Customers

Correct Answer: C. Power users, developers, practitioners

Explanation: Agent Studio is intended for users who build, customize and manage AI agents.

Q28. The Generative AI landscape requires infrastructure with specialized components. What component provides high-bandwidth, low-latency connectivity to ensure smooth data flow?

A. High performance computing
B. High performance storage
C. Open software
D. Networking (Google's global fiber network)

Correct Answer: D. Networking (Google's global fiber network)

Explanation: Google's global network provides high-bandwidth, low-latency connectivity for distributed AI workloads.

Q29. When considering data quality for AI models, which dimension measures whether the data is acceptable in terms of format or range?

A. Data Freshness
B. Data Accuracy
C. Data Validity
D. Data Uniqueness

Correct Answer: C. Data Validity

Explanation: Validity checks whether data conforms to expected formats, types, ranges and rules.

Q30. When training an AI model, which data quality dimension assesses whether the data accurately represents the problem domain the model is designed to address?

A. Data Completeness
B. Data Consistency
C. Data Relevance
D. Data Volume

Correct Answer: C. Data Relevance

Explanation: Relevant data represents the actual problem domain and helps the model learn useful patterns.

Q31. Large Language Models (LLMs) are normally pre-trained on a large corpus of text. What subsequent step is typically required to tailor the model for a specific task?

A. Fine-tuning
B. Algorithmic debugging
C. Parameter reduction
D. Data clustering

Correct Answer: A. Fine-tuning

Explanation: Fine-tuning adapts a pre-trained model to a particular task, domain or behavior.

Q32. Which Google Generative AI model family is described as performing sophisticated multimodal reasoning across multiple tasks and domains?

A. Imagen
B. Veo models
C. Gemma family
D. Gemini (Pro / Flash / Flash-Lite)

Correct Answer: D. Gemini (Pro / Flash / Flash-Lite)

Explanation: Gemini models support multimodal capabilities such as processing text, images, audio and video.

Q33. The Gemini thinking models analyze and plan responses before outputting content. What specific feature provides insights about the model's reasoning, thereby improving transparency and trust?

A. Thinking budgets
B. Agentic planning
C. Thought summaries
D. Multi-step data transformation

Correct Answer: C. Thought summaries

Explanation: Thought summaries provide a high-level explanation of the model's reasoning process without exposing private internal reasoning.

Q34. When generating novel videos from text and images, which specialized Google Gen AI model is utilized?

A. Gemini
B. Veo models
C. Imagen
D. LaMDA

Correct Answer: B. Veo models
Explanation: Veo is Google's generative video model family, designed to create videos from prompts and visual inputs.



Important distinctions for the exam
Cloud Spanner vs Bigtable: Spanner is relational and supports SQL; Bigtable is a NoSQL wide-column database.
Dataproc vs Dataflow: Dataproc runs Spark/Hadoop; Dataflow runs Apache Beam pipelines.
Cloud Run minimum vs maximum instances: Minimum reduces cold starts; maximum controls scaling limits.
Ops Agent vs Cloud Trace: Ops Agent collects logs and metrics; Cloud Trace analyzes request latency.
Artifact Registry Reader vs Writer: Reader pulls images; Writer pushes images.
Gemini vs Veo vs Imagen: Gemini handles multimodal AI tasks; Veo generates videos; Imagen generates images.
