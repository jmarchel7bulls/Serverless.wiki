![Serverless](https://github.com/user-attachments/assets/99d1ffba-424d-488a-8d5d-cba59ad63e2b)

The master node comprises Knative components, Prometheus, and an EMS client, among other possible components. The Knative components manage the serverless functions, collecting metrics from these functions and feeding them into Prometheus. Prometheus is responsible for pulling these metrics and making them available to the EMS client, which then further processes and sends these metrics to the overall system for monitoring and analysis.

Serverless functions are executed on serverless platform worker nodes. Each worker node can host multiple serverless functions, which are managed by the Knative components on the master node. The deployment includes a mechanism to scale these serverless platform virtual machines (VMs) based on the metrics collected and analyzed, ensuring that the system can dynamically adjust to the workload.

Additionally, the Knative components include a networking layer, specifically Kourier, which manages the networking aspects of serverless functions. Kourier handles the routing of requests to the appropriate serverless functions, ensuring efficient communication within the serverless platform.

