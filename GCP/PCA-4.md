CI/CD, KUBERNETES, IAM, SERVICE ACCOUNTS AND GENERATIVE AI AGENTS

Q1. Which service completes the CI/CD pipeline?

A. Dataproc
B. Pub/Sub
C. Cloud Deploy
D. Cloud Build
E. Cloud Storage

Correct Answer: C. Cloud Deploy

Explanation: Cloud Build builds and tests applications, while Cloud Deploy manages delivery and deployment across environments such as development, staging and production.

Q2. How do you test a risky update to an App Engine application with a small percentage of live traffic (Canary Release)?

A. Deploy a new version, use traffic splitting to test a percentage.
B. Create a second App Engine project, then redirect a subset of users.
C. Create a separate isolated test project and onboard users.
D. Deploy as default temporarily, then roll it back.

Correct Answer: A. Deploy a new version and use traffic splitting.

Explanation: App Engine traffic splitting allows you to gradually direct a percentage of live traffic to a new version.

Q3. The basic unit of deployment in Kubernetes is:

A. A service
B. A node
C. A pod
D. A container

Correct Answer: C. A pod

Explanation: A Pod is the smallest deployable Kubernetes unit. It contains one or more containers.

Q4. Which command is used to create a Kubernetes cluster?

A. kubectl node create
B. kubectl cluster create
C. gcloud kubernetes clusters create
D. gcloud container clusters create

Correct Answer: D. gcloud container clusters create

Explanation: This is the Google Cloud CLI command used to create a GKE cluster.

Q5. A company wants to connect cloud applications to an Oracle database in its data center. Requirements are a maximum of 5 Gbps of data and an end-to-end SLA of 99%.

A. Implement a high-throughput Cloud VPN connection.
B. Cloud Router with VPN.
C. Dedicated Interconnect.
D. Partner Interconnect.

Correct Answer: D. Partner Interconnect

Explanation: Partner Interconnect provides private connectivity through a supported service provider. The actual SLA depends on the configuration and redundancy.

Q6. How do you check the cost of running a BigQuery query before it is triggered?

A. Add ESTIMATE clause at the end of the query.
B. Check how much data will be processed and provide this amount to GCP calculator.
C. This cannot be done; you will only see it in the billing report at the end of the month.
D. Search for the price section in the query metadata.

Correct Answer: B. Check how much data will be processed and provide this amount to GCP calculator.

Explanation: BigQuery provides a query validator and dry-run capability to estimate bytes processed before executing a query. The estimated data volume can be used to calculate costs.

Q7. A developer needs to run a script that requires the permissions of a specific Service Account without downloading a long-lived JSON key. Which IAM role must you grant to the developer's user account on the target Service Account to allow impersonation?

A. roles/iam.serviceAccountUser
B. roles/iam.serviceAccountTokenCreator
C. roles/editor
D. roles/iam.securityAdmin

Correct Answer: B. roles/iam.serviceAccountTokenCreator

Explanation: Service Account Token Creator allows users to generate short-lived credentials and impersonate a service account.

Q8. You need to provide a temporary link to an external contractor so they can upload a large file to a private Cloud Storage bucket. The link should expire in 30 minutes. Which type of short-lived credential is best suited for this task?

A. OAuth2 Access Token
B. Service Account JSON Key
C. Signed URL
D. Google Cloud ID Token

Correct Answer: C. Signed URL

Explanation: Signed URLs provide time-limited access to specific Cloud Storage objects or upload operations without requiring the recipient to have a Google account.

Q9. Your team is deploying an application on GKE that needs to access BigQuery. You want to avoid downloaded JSON Service Account keys. Which GKE feature should you implement?

A. Node Authorization
B. VPC Service Controls
C. Cloud KMS Key Management
D. Workload Identity

Correct Answer: D. Workload Identity

Explanation: Workload Identity allows Kubernetes workloads to access Google Cloud services using IAM identities without storing long-lived service account keys.

Q10. You are creating a short-lived access token for a Service Account using the gcloud CLI. By default, what is the maximum lifetime allowed for this token unless specifically configured otherwise in the organization policy?

A. 15 minutes
B. 7 days
C. 24 hours
D. 1 hour

Correct Answer: D. 1 hour

Explanation: Service account access tokens generally have a maximum lifetime of one hour by default.

Q11. When configuring Workload Identity on GKE, you must establish a relationship between two different service accounts. Which two identities are being linked?

A. A Google User Account and a Google Cloud Service Account.
B. A Google Cloud Service Account and a Kubernetes Service Account.
C. A GKE Node Service Account and a Compute Engine Default Service Account.
D. A Kubernetes Cluster Role and an IAM Custom Role.

Correct Answer: B. A Google Cloud Service Account and a Kubernetes Service Account.

Explanation: Workload Identity Federation for GKE connects a Kubernetes Service Account (KSA) with a Google Cloud Service Account (GSA).

Q12. A developer needs to act as a service account to run a specific script without downloading a permanent JSON key. Which IAM role must be granted to the developer on the service account to allow impersonation?

A. Security Reviewer (roles/iam.securityReviewer)
B. Service Account User (roles/iam.serviceAccountUser)
C. Service Account Admin (roles/iam.serviceAccountAdmin)
D. Service Account Token Creator (roles/iam.serviceAccountTokenCreator)

Correct Answer: D. Service Account Token Creator

Explanation: This role allows the developer to generate short-lived credentials and impersonate the service account.

Q13. You want to generate a credential for a service account that automatically expires after 1 hour. Which type of credential should you create?

A. SSH Key
B. API Key
C. Service Account JSON Key
D. OAuth 2.0 Access Token

Correct Answer: D. OAuth 2.0 Access Token

Explanation: OAuth 2.0 access tokens are short-lived credentials. A service account JSON key is a long-lived credential unless revoked.

Q14. What is the Google-recommended method for allowing a GKE application to securely access Google Cloud services like Cloud Storage?

A. Grant the GKE Node's default service account access to the entire project.
B. Download a service account JSON key and store it as a Kubernetes Secret.
C. Hardcode the service account credentials into the application's environment variables.
D. Use Workload Identity to map a Kubernetes Service Account to a Google Cloud Service Account.

Correct Answer: D. Use Workload Identity.

Explanation: Workload Identity follows the principle of least privilege and avoids long-lived service account keys.

Q15. When configuring Workload Identity, which IAM policy binding must be added to the Google Cloud Service Account (GSA)?

A. Grant the GSA the roles/container.developer role.
B. Allow the GSA to access the GKE cluster's API server.
C. Allow the GSA to act as the Project Editor.
D. Allow the Kubernetes Service Account (KSA) to act as the GSA via the Workload Identity User role.

Correct Answer: D. Allow the KSA to act as the GSA via the Workload Identity User role.

Explanation: Grant roles/iam.workloadIdentityUser to the appropriate Kubernetes Service Account principal on the Google Cloud Service Account.

Q16. A Cloud Engineer is using the gcloud CLI to impersonate a service account for a single command. Which flag should they append to the command?

A. --impersonate-service-account=[ACCOUNT_EMAIL]
B. --service-account=[ACCOUNT_NAME]
C. --use-short-lived-credentials
D. --identity-delegation=[ACCOUNT_EMAIL]

Correct Answer: A. --impersonate-service-account=[ACCOUNT_EMAIL]

Explanation: This flag allows a user to execute a gcloud command using the identity of another service account.

Q17. Gemini Enterprise Agent Platform is defined as a managed, end-to-end platform for what specific area on Google Cloud?

A. Data warehousing and analytics
B. AI & ML Platform
C. Traditional relational databases
D. Quantum computing infrastructure

Correct Answer: B. AI & ML Platform

Explanation: The platform provides capabilities for building, deploying, managing and scaling AI models and agents.

Q18. Model Garden, located on Gemini Enterprise Agent Platform, helps users discover, customize and deploy models from Google, Partners, and which third source?

A. Proprietary enterprise vendors
B. Research universities only
C. Open Source
D. Early-stage startups

Correct Answer: C. Open Source

Explanation: Model Garden provides access to Google models, partner models and open-source models.

Q19. What capability in Gemini Enterprise Agent Platform is specifically used for embeddings and efficiently managing the storage and retrieval of vectors for similarity search?

A. AutoML Workflow
B. Custom Models
C. Vector Search
D. Colab Enterprise

Correct Answer: C. Vector Search

Explanation: Vector Search enables similarity search using vector embeddings, commonly used in semantic search and retrieval-augmented generation (RAG).

Q20. Google AI Studio is characterized as a free, web-based developer tool that requires what specific type of account for usage?

A. A paid Google Cloud Platform account
B. A managed enterprise login
C. A Google/Gmail account
D. An academic research license

Correct Answer: C. A Google/Gmail account

Explanation: Google AI Studio is accessible using a Google account and provides tools for experimenting with Gemini models.

Q21. Which capability is listed as being supported by the Agent Studio tooling?

A. Quantum optimization
B. Robotics control
C. Multimodal generation
D. Traditional predictive modeling

Correct Answer: C. Multimodal generation

Explanation: Generative AI agent platforms support multimodal capabilities involving text, images, audio and other data types.

Q22. Which of the following is a security and governance feature exclusive to Agent Studio, demonstrating its enterprise readiness?

A. Free API Key access
B. Simple web-based prototyping
C. Data Privacy and Data Residency
D. Data Sharing with Google for service improvement

Correct Answer: C. Data Privacy and Data Residency

Explanation: Enterprise AI platforms provide governance and data protection capabilities to help organizations meet compliance requirements.

Q23. The fundamental cycle of an AI agent trying to achieve a goal is described by which three actions?

A. Predict, Compute, Deploy
B. Train, Validate, Test
C. Observe, Act, Achieve
D. Input, Process, Output

Correct Answer: C. Observe, Act, Achieve

Explanation: An AI agent observes its environment, takes actions and works toward achieving its goal.

Q24. Which characteristic of AI agents means they can learn from experience and continually enhance their execution over time?

A. Autonomous action
B. Reasoning and planning
C. Multi-agent collaboration
D. Continuous learning

Correct Answer: D. Continuous learning

Explanation: Continuous learning refers to improving performance based on experience and feedback.

Q25. Which Google Cloud Agent strategy involves utilizing agent frameworks like LangGraph, AG2 or CrewAI and deploying them on the Gemini Enterprise Agent Platform Agent Engine?

A. Use Google Cloud agents
B. Bring in partner agents
C. Build your own agents
D. Interoperability protocols

Correct Answer: C. Build your own agents

Explanation: This approach allows developers to use external frameworks to build customized agents and deploy them using Google Cloud infrastructure.

Q26. Within the Customer Engagement Suite, which component helps supercharge Customer Support Representatives by offering real-time coaching and automating call summaries?

A. Conversational Agents
B. Conversational Insights
C. Agent Assist
D. Contact Center as a Service

Correct Answer: C. Agent Assist

Explanation: Agent Assist helps human support representatives with real-time recommendations, information and automated conversation summaries.

Q27. Which specific API function is used to transcribe meetings, calls or video content into text?

A. Translation API
B. Text-to-Speech API
C. Speech-to-Text API
D. Cloud Vision API

Correct Answer: C. Speech-to-Text API

Explanation: Speech-to-Text converts audio into written text using speech recognition.

Q28. Which Gemini feature focuses on managing cloud applications by generating architecture, verifying configurations and helping with troubleshooting?

A. Gemini Code Assist
B. Gemini in Looker
C. Gemini Cloud Assist
D. Gemini in Security Command Center

Correct Answer: C. Gemini Cloud Assist

Explanation: Gemini Cloud Assist helps cloud administrators and architects design, manage and troubleshoot Google Cloud environments.

Important IAM distinctions for the exam
roles/iam.serviceAccountUser: Allows a user to attach or use a service account in supported operations.
roles/iam.serviceAccountTokenCreator: Allows impersonation and generation of short-lived credentials.
roles/iam.workloadIdentityUser: Allows a Kubernetes workload identity to impersonate its associated Google Cloud service account.
roles/artifactregistry.reader: Allows pulling container images.
Signed URL: Provides temporary access to a specific Cloud Storage resource.
OAuth Access Token: Provides temporary authenticated access to Google Cloud APIs.
