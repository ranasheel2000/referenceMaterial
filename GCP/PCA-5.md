 SERVERLESS, DATA ENGINEERING, CLOUD STORAGE, NETWORKING AND IAM

Q1. Which solution can be used to trigger a Cloud Function, so it can ingest and process an image in the image tagging pipeline?

A. Pub/Sub
B. Cloud Bigtable
C. Firestore
D. Dataflow

Correct Answer: A. Pub/Sub

Explanation: Pub/Sub can trigger event-driven processing. Cloud Storage events can also trigger Cloud Functions directly through Eventarc.

Q2. What is the best-practice security strategy for PII data on Cloud Storage?

A. Read-only access to users, and default ACL on bucket
B. No Cloud IAM roles to users, and granular ACLs on bucket
C. Signed URL with expiration
D. Public access, random names, and share URLs in confidence

Correct Answer: C. Signed URL with expiration (best available option for temporary access).

Explanation: Signed URLs provide temporary, controlled access to private objects. However, for general PII protection, the preferred approach is IAM-based least-privilege access, uniform bucket-level access, and preventing public access. None of the choices fully describes the ideal overall security strategy.

Q3. A cron job checks a Cloud Storage bucket every 10 minutes for new files. You can improve response time by:

A. Using an App Engine Flexible application
B. Running the cron job every minute
C. Using a Kubernetes pod
D. Using a Cloud Function

Correct Answer: D. Using a Cloud Function

Explanation: Cloud Functions can respond automatically to Cloud Storage events, eliminating the need for periodic polling.

Q4. Which is an advantage of App Engine Standard over App Engine Flexible?

A. Supports 3rd-party binaries
B. SSH access
C. Scales to zero
D. Allows ephemeral disk

Correct Answer: C. Scales to zero

Explanation: App Engine Standard can scale down to zero instances when there is no traffic, reducing costs.

Q5. What's the easiest way to host a static website in GCP?

A. Deploy it to App Engine.
B. Use a GCS bucket for storage and create a global Load Balancer with GCS bucket as a backend.
C. Use GCP Marketplace to deploy a CMS, e.g. WordPress.
D. Deploy a single VM and install a web server there.

Correct Answer: B. Use a GCS bucket and a global Load Balancer.

Explanation: Cloud Storage can host static website content, and an external Application Load Balancer with a backend bucket provides global delivery and HTTPS support.

Q6. You have a new stateless Python web app; you can't predict the load. Which compute option would be optimal?

A. Compute Engine
B. Cloud Functions
C. Kubernetes Engine
D. App Engine

Correct Answer: D. App Engine

Explanation: App Engine is a managed application platform that automatically scales based on incoming traffic. App Engine Standard is particularly suitable for applications that need scale-to-zero.

Q7. Migrating to Google Cloud: in the current on-premises environment, VMs have an NFS storage mounted for accessing shared storage. What native GCP service can be used for this use case?

A. Cloud Storage
B. A relational database
C. A document database
D. Cloud Filestore

Correct Answer: D. Cloud Filestore

Explanation: Cloud Filestore is a managed NFS file storage service that can be mounted by multiple Compute Engine VMs and GKE workloads.

Q8. What's a cost-effective way to run non-critical Apache Spark jobs on Dataproc?

A. Set up a cluster in high availability mode with high-memory machine types. Add 10 additional local SSDs.
B. Set up a cluster in high availability mode with default machine types. Add 10 additional preemptible worker nodes.
C. Set up a cluster in standard mode with high-memory machine types. Add 10 additional preemptible worker nodes.
D. Set up a cluster in standard mode with the default machine types. Add 10 additional local SSDs.

Correct Answer: C. Set up a cluster in standard mode with high-memory machine types and additional preemptible worker nodes.

Explanation: Standard mode is less expensive than high availability mode. Preemptible/Spot workers reduce costs for interruptible workloads. The machine type should be selected based on actual workload requirements.

Q9. Source data is streamed in bursts and must be transformed before use. What services would you use?

A. Use Cloud Bigtable for fast input and cbt for ETL.
B. Ingest data to Cloud Storage. Use Dataproc for ETL.
C. Use Pub/Sub to buffer the data, and then use BigQuery for ETL.
D. Use Pub/Sub to buffer the data, and then use Dataflow for ETL.

Correct Answer: D. Use Pub/Sub to buffer the data, and then use Dataflow for ETL.

Explanation:

Pub/Sub ingests and buffers streaming messages.
Dataflow processes and transforms streaming data.
The transformed data can then be sent to BigQuery or other destinations.

Q10. What are three Google Cloud services commonly used together in data engineering solutions?

A. Dataproc, Cloud SQL, BigQuery.
B. Pub/Sub, Dataflow, BigQuery.
C. Pub/Sub, Google Kubernetes Engine, Cloud Spanner.
D. Cloud Bigtable, Dataproc, Cloud Spanner.

Correct Answer: B. Pub/Sub, Dataflow, BigQuery.

Explanation:

Pub/Sub: Data ingestion.
Dataflow: Data processing and transformation.
BigQuery: Data warehousing and analytics.

Q11. You have deployed an application to Kubernetes Engine, and are using the Cloud SQL proxy container to make the Cloud SQL database available to the services running on Kubernetes. You are notified that the application is reporting database connection issues. Your company policies require a post-mortem. What should you do?

A. Use gcloud sql instances restart.
B. Validate that the Service Account used by the Cloud SQL proxy container still has the Cloud Build Editor role.
C. In the GCP Console, navigate to Cloud Logging. Consult logs for Kubernetes Engine and Cloud SQL.
D. In the GCP Console, navigate to Cloud SQL. Restore the latest backup. Use kubectl to restart all pods.

Correct Answer: C. Consult Cloud Logging for Kubernetes Engine and Cloud SQL.

Explanation: Cloud Logging provides diagnostic information from both GKE workloads and Cloud SQL. Investigating logs helps identify the root cause before taking corrective action.

Q12. Your company is running a stateless application on a Compute Engine instance. The application is used heavily during regular business hours and lightly outside of business hours. Users are reporting that the application is slow during peak hours. You need to optimize the application's performance. What should you do?

A. Create a snapshot of the existing disk. Create an instance template from the snapshot. Create an autoscaled managed instance group from the instance template.
B. Create a snapshot of the existing disk. Create a custom image from the snapshot. Create an autoscaled managed instance group from the custom image.
C. Create a custom image from the existing disk. Create an instance template from the custom image. Create an autoscaled managed instance group from the instance template.
D. Create an instance template from the existing disk. Create a custom image from the instance template. Create an autoscaled managed instance group from the custom image.

Correct Answer: C. Create a custom image from the existing disk, create an instance template, and create an autoscaled MIG.

Explanation:

Create a custom image from the existing VM's boot disk.
Create an instance template using the custom image.
Create a Managed Instance Group.
Configure autoscaling based on CPU utilization or another suitable metric.

This allows the application to scale horizontally during peak hours.

Q13. You created a new project, but due to an organization policy restriction, no VPC was created. What are the effects of such a project, without a VPC? (Choose 2)

A. You can still create all GCP resources as normal.
B. You can't create a GCE VM.
C. You cannot create a Cloud Function.
D. You cannot create a GCS bucket.
E. You cannot create a GKE cluster.

Correct Answers: B and E.

B. You can't create a GCE VM without a network.
E. You cannot create a GKE cluster without the required VPC networking.

Explanation: Compute Engine VMs and GKE clusters require VPC networking. Cloud Storage buckets do not require a VPC.

Note: Some Cloud Functions configurations can operate without a user-created VPC.

Q14. You are running a cluster on Kubernetes Engine to serve a web application. Users report that a specific part of the application is not responding anymore. You notice that all pods of your deployment keep restarting after 2 seconds. The application writes logs to standard output. You want to inspect the logs to find the cause of the issue. Which approach can you take?

A. Review the Cloud Logging for each Compute Engine instance that is serving as a node in the cluster.
B. Review the Cloud Logging for the specific Kubernetes Engine container that is serving the unresponsive part of the application.
C. Connect to the cluster using gcloud credentials and connect to a container in one of the pods to read the logs.
D. Review the Serial Port logs for each Compute Engine instance that is serving as a node in the cluster.

Correct Answer: B. Review Cloud Logging for the specific Kubernetes Engine container.

Explanation: GKE container logs written to standard output and standard error are collected by Cloud Logging. You can inspect logs for individual containers, including containers that have restarted.

Q15. You are using a single Cloud SQL instance to serve your application from a specific zone. You want to introduce high availability. What should you do?

A. Create a read replica instance in a different region.
B. Create a regional instance in a different region.
C. Create a read replica instance in the same region, but in a different zone.
D. Change your existing Cloud SQL instance into a regional instance.

Correct Answer: D. Change your existing Cloud SQL instance into a regional instance.

Explanation: Cloud SQL regional high availability provides a primary and standby instance across different zones in the same region. Automatic failover improves availability.

Q16. Your company wants to start using Google Cloud resources but wants to retain its on-premises Active Directory domain controller for identity management. What should you do?

A. Use the Admin Directory API to authenticate against the Active Directory domain controller.
B. Use Google Cloud Directory Sync to synchronize Active Directory usernames with cloud identities and configure SAML SSO.
C. Use Cloud Identity-Aware Proxy configured to use the on-premises Active Directory domain controller as an identity provider.
D. Use Compute Engine to create an Active Directory domain controller that is a replica of the on-premises AD domain controller using Google Cloud Directory Sync.

Correct Answer: B. Use Google Cloud Directory Sync and configure SAML SSO.

Explanation:

Google Cloud Directory Sync synchronizes identity information from Active Directory to Google Cloud identities.
SAML Single Sign-On allows users to authenticate through the organization's existing identity provider.

Q17. You are designing an application for use only during business hours. For the minimum viable product release, you'd like to use a managed product that automatically scales to zero so you don't incur costs when there is no activity. Which primary compute resource should you choose?

A. Cloud Functions
B. Google Compute Engine
C. Google Kubernetes Engine
D. App Engine Flexible Environment

Correct Answer: A. Cloud Functions

Explanation: Cloud Functions is an event-driven serverless compute service that can scale to zero when there are no requests or events.

Q18. The development team has provided you with a Kubernetes Deployment file. You have no infrastructure yet and need to deploy the application. What should you do?

A. Use gcloud to create a Kubernetes cluster. Use Deployment Manager to create the deployment.
B. Use gcloud to create a Kubernetes cluster. Use kubectl to create the deployment.
C. Use kubectl to create a Kubernetes cluster. Use Deployment Manager to create the deployment.
D. Use kubectl to create a Kubernetes cluster. Use kubectl to create the deployment.

Correct Answer: B. Use gcloud to create a Kubernetes cluster and kubectl to create the deployment.

Explanation:

gcloud creates and manages the GKE cluster.
kubectl applies Kubernetes deployment manifests to the cluster.

Example:

gcloud container clusters create my-cluster

kubectl apply -f deployment.yaml

Q19. The question stem is missing from the supplied quiz. The available answers are:

A. Create Service Accounts in both projects and assign them corresponding projects' Owner role.
B. Create a Service Account in the new project and grant it Org Admin role.
C. Create a Service Account in the new project and grant it roles/datastore.user role in the Datastore project.
D. Create a Service Account in the legacy project and grant it roles/datastore.user role.

Likely Correct Answer: C. Create a Service Account in the new project and grant it roles/datastore.user in the Datastore project.

Explanation: If an application running in one project needs access to Datastore resources in another project, create its service account in the application project and grant the required role in the resource-owning project.

This follows the principle of least privilege.

Q20. You are creating a new service account to be used by an application running on Compute Engine. The application only needs to write data to a specific Cloud Storage bucket. Following the principle of least privilege, how should you configure the IAM policy?

A. Grant the service account the roles/storage.objectCreator role on the specific bucket only.
B. Add the service account to a Google Group that has Owner permissions.
C. Grant the service account the roles/storage.admin role at the project level.
D. Grant the service account the roles/editor role at the project level.

Correct Answer: A. Grant roles/storage.objectCreator on the specific bucket only.

Explanation: Storage Object Creator allows creating new objects without granting unnecessary project-wide permissions.

Q21. An administrator needs to attach a custom service account to a new Compute Engine instance during creation. Which IAM role must the administrator possess on the service account itself to perform this action?

A. roles/iam.serviceAccountAdmin
B. roles/iam.roleViewer
C. roles/compute.instanceAdmin
D. roles/iam.serviceAccountUser

Correct Answer: D. roles/iam.serviceAccountUser

Explanation: Service Account User allows an administrator to attach or use a service account when creating resources such as Compute Engine instances.

Q22. You need to allow a developer to run a migration script as a privileged service account, but you want to avoid generating or distributing a static JSON key file. What is the most secure method to achieve this?

A. Grant the developer the roles/iam.serviceAccountTokenCreator role on the service account to allow impersonation.
B. Email the developer a base64-encoded string of the service account key.
C. Hardcode the service account credentials into the migration script.
D. Temporarily grant the developer the Owner role for the duration of the script execution.

Correct Answer: A. Grant roles/iam.serviceAccountTokenCreator.

Explanation: Service Account Token Creator allows the developer to impersonate the service account and generate short-lived credentials without downloading a permanent JSON key.

Q23. When creating a user-managed service account via the gcloud command-line tool, what is the correct format for the automatically generated email address associated with the account?

A. [PROJECT_ID]-compute@developer.gserviceaccount.com
B. [ACCOUNT_NAME]@[PROJECT_ID].iam.gserviceaccount.com
C. [ACCOUNT_NAME]@google.com
D. admin@[PROJECT_ID].cloud.google

Correct Answer: B. [ACCOUNT_NAME]@[PROJECT_ID].iam.gserviceaccount.com

Explanation: User-managed service accounts follow this email format:

ACCOUNT_NAME@PROJECT_ID.iam.gserviceaccount.com

Q24. You want to audit which users have the ability to manage the IAM permissions of a specific service account. Where should you look to find the policy that controls who can change the service account's own IAM policy?

A. The organization's default Editor role definition.
B. The Cloud Audit Logs specifically filtered for Write actions.
C. The IAM policy specifically attached to that individual Service Account resource.
D. The Project-level IAM policy.

Correct Answer: C. The IAM policy attached to that individual Service Account resource.

Explanation: A service account has its own IAM policy. This policy determines which users or groups can administer that service account and modify its permissions.

Q25. Which of the following is the most efficient way to create a new service account named data-processor in your project using the Google Cloud CLI?

A. gcloud compute instances create data-processor --service-account
B. gcloud auth login data-processor
C. gcloud iam service-accounts create data-processor
D. gcloud iam roles create data-processor

Correct Answer: C. gcloud iam service-accounts create data-processor

Explanation: This is the correct Google Cloud CLI command to create a user-managed service account.

Q26. You need to give a service account the ability to read objects from a specific Cloud Storage bucket, and nothing else. Which role adheres best to the principle of least privilege?

A. roles/editor
B. roles/storage.admin
C. roles/storage.objectViewer
D. roles/viewer

Correct Answer: C. roles/storage.objectViewer

Explanation: Storage Object Viewer allows reading and listing objects in Cloud Storage without granting permission to modify or delete them.

Q27. You are creating a new Compute Engine instance. What is the process for assigning a specific non-default service account to this VM during creation?

A. The VM automatically uses the project's Owner identity unless a JSON key is uploaded.
B. Assign the Service Account User role to the VM's hardware ID in the IAM console.
C. Specify the service account email in the Identity and API access section of the instance configuration.
D. Instances always use the Compute Engine default service account and cannot be changed.

Correct Answer: C. Specify the service account email in the Identity and API access section.

Explanation: During VM creation, select the required service account under Identity and API access. The person creating the VM must also have the appropriate Service Account User permission.

Q28. A developer needs to run a local script that authenticates as a service account named app-deployer without using a service account key. Which role should you grant the developer on that specific service account?

A. roles/iam.securityAdmin
B. roles/iam.serviceAccountUser
C. roles/iam.serviceAccountTokenCreator
D. roles/iam.workloadIdentityUser

Correct Answer: C. roles/iam.serviceAccountTokenCreator

Explanation: For local scripts that impersonate a service account and obtain short-lived credentials, Service Account Token Creator is the appropriate role.

Q29. When managing the IAM permissions of a service account, where should you apply a role binding to allow that service account to manage Pub/Sub topics across the entire project?

A. Inside the code of the application using the service account.
B. At the Service Account level in the IAM console.
C. At the Project level in the IAM console.
D. In the metadata of the VM instance where the service account is attached.

Correct Answer: C. At the Project level in the IAM console.

Explanation: To manage Pub/Sub topics across a project, grant the service account the appropriate Pub/Sub IAM role at the project level. For example, roles/pubsub.editor if topic management and broader Pub/Sub editing permissions are required.

WEEK 6 COMPLETE
IMPORTANT EXAM REVISION – WEEK 6
Topic	Key concept
Pub/Sub	Event ingestion and message buffering
Cloud Functions	Event-driven serverless compute
App Engine Standard	Supports scale-to-zero
Cloud Storage	Static website content and object storage
Cloud Filestore	Managed NFS shared storage
Dataproc	Managed Apache Spark and Hadoop
Spot VMs	Low-cost interruptible workloads
Dataflow	Streaming and batch ETL
BigQuery	Data warehouse and analytics
GKE Logging	Container logs in Cloud Logging
Cloud SQL HA	Primary and standby across zones
Google Cloud Directory Sync	Synchronizes AD identities
Custom Image	Reusable VM operating system image
Managed Instance Group	VM scaling and management
Storage Object Creator	Create objects in a bucket
Storage Object Viewer	Read objects in a bucket
Service Account User	Attach/use service accounts
Service Account Token Creator	Impersonate service accounts
Service Account Email	name@project.iam.gserviceaccount.com
IAM Policy	Controls permissions on resources
gcloud iam service-accounts create	Creates a service account
Workload Identity	Keyless workload authentication
Important IAM roles – Must remember
IAM role	Main purpose
roles/iam.serviceAccountUser	Attach or use a service account
roles/iam.serviceAccountTokenCreator	Generate tokens and impersonate a service account
roles/iam.workloadIdentityUser	Allow a KSA to impersonate a GSA
roles/storage.objectCreator	Create Cloud Storage objects
roles/storage.objectViewer	Read Cloud Storage objects
roles/storage.admin	Full Cloud Storage administration
roles/pubsub.editor	Manage Pub/Sub resources


**High-priority exam concepts**
Pub/Sub + Dataflow + BigQuery: A common streaming data architecture.
Cloud Functions: Choose for event-driven workloads and scale-to-zero requirements.
Cloud Filestore: Choose when migrating workloads that require shared NFS storage.
Spot VMs: Choose for fault-tolerant batch processing where interruption is acceptable.
Regional Cloud SQL: Provides high availability across zones.
Managed Instance Groups: Use autoscaling to handle variable VM workloads.
Cloud Logging: Use it to investigate application and container failures.
Service Account Token Creator: Choose for keyless service account impersonation.
Service Account User: Choose when attaching a service account to a VM.
Least Privilege: Assign IAM roles at the narrowest practical resource level.

