# ☁️ Cloud-Based Event Notification System Using Microsoft Azure

![Azure](https://img.shields.io/badge/Cloud-Microsoft%20Azure-0078D4?logo=microsoftazure&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Event--Driven-purple)
![Compute](https://img.shields.io/badge/Compute-Serverless-orange)
![Status](https://img.shields.io/badge/Deployment-Successful-brightgreen)

A cloud-based event notification system developed using **Microsoft Azure**, designed to process incoming events and automatically deliver email notifications through a serverless, event-driven architecture.

The project demonstrates the integration of Azure Functions, Azure Communication Services, and Application Insights to build, deploy, monitor, and operate a cloud-based notification workflow.

---

## 👨‍💻 Project Information

| Field | Details |
|---|---|
| Project Name | Cloud-Based Event Notification System |
| Student | Atharvan Joshi |
| UID | 23BCS12042 |
| University | Chandigarh University |
| Domain | Cloud Computing |
| Cloud Provider | Microsoft Azure |
| Primary Language | Refer to implementation source |
| Project Status | Azure infrastructure deployed; email delivery tested |

---

## 📌 Overview

Modern applications frequently need to respond to events and notify users automatically.

This project explores a serverless approach to event processing and email notification using Microsoft Azure.

The system is designed to:
- Receive and process incoming events.
- Trigger backend event-handling logic.
- Generate email notifications based on event information.
- Deliver notifications using Azure Communication Services.
- Monitor execution, application traces, and errors through Application Insights.

The objective is to demonstrate how multiple managed cloud services can work together to provide a scalable and maintainable notification architecture.

## 🏗️ Architecture

The application follows an event-driven architecture.

### High-Level Workflow

1. An event is received by the backend.
2. Azure Functions handles the event-processing logic.
3. The application generates the relevant notification details.
4. Azure Communication Services Email handles email delivery.
5. Application Insights collects execution traces, logs, and exceptions.

### Architecture Components

| Component | Responsibility |
|---|---|
| Azure Functions | Serverless backend processing |
| Azure Communication Services | Communication infrastructure |
| Azure Communication Services Email | Email notification delivery |
| Azure Application Insights | Logging, monitoring, and diagnostics |
| Azure App Service Plan | Function hosting infrastructure |
| Azure Resource Group | Resource organization and management |

---

## 🛠️ Technologies Used

- Microsoft Azure
- Azure Functions
- Azure Communication Services
- Azure Communication Services Email
- Azure Application Insights
- Azure Resource Manager
- Event-Driven Architecture
- Serverless Computing
- Git and GitHub

---

## ☁️ Azure Deployment

The project infrastructure was deployed on Microsoft Azure.

### Deployed Resources

| Azure Resource | Resource Name |
|---|---|
| Resource Group | `rg-event-notification` |
| Function App | `func-event-notify-4821` |
| Email Communication Service | `ecs-event-notify-4821` |
| Communication Service | `acs-event-notify-4821` |
| Application Insights | `func-event-notify-4821` |
| App Service Plan | `ASP-rgeventnotification-95eb` |

**Deployment Region:** Poland Central (for regional resources).

### Email Domain Configuration

The Azure-managed email domain was provisioned and verified.

The following authentication checks were successfully completed:

- SPF Verification
- DKIM Verification
- DKIM2 Verification

The verified email domain was subsequently connected to Azure Communication Services.

Actual email delivery was tested successfully.

---

## 📊 Monitoring and Logging

Azure Application Insights was integrated to monitor application execution and troubleshoot issues.

The monitoring implementation captures:

- Event reception logs.
- Email notification event traces.
- Application execution information.
- Error-level exceptions.
- Function execution diagnostics.

Kusto Query Language (KQL) was used to inspect application traces.

Example query:

```kusto
traces
| where timestamp > ago(30m)
| where message contains "Email Notification"
    or message contains "Event Details"
    or severityLevel >= 3
| order by timestamp desc
```

This query helps identify email notification events, incoming event details, and application errors.

---

## 🧪 Testing and Validation

The deployed infrastructure and notification workflow were tested using the Azure Portal.

| Test | Result |
|---|---|
| Azure Resource Deployment | Successful |
| Function App Deployment | Successful |
| Email Domain Provisioning | Successful |
| SPF Verification | Verified |
| DKIM Verification | Verified |
| DKIM2 Verification | Verified |
| Communication Service Domain Connection | Successful |
| Actual Email Delivery | Successfully tested |
| Application Insights Logging | Operational |

Note: Email deliverability can be affected by spam filtering and recipient-side policies. The initial test email was received in the spam folder.

---

## 📸 Project Screenshots

Screenshots documenting the deployment and implementation will be added here.

Suggested evidence:

1. Azure Resource Group Overview
2. Azure Function App Overview
3. Successful Azure Deployment
4. Application Insights Logs
5. Verified Email Domain
6. Connected Communication Service Domain
7. Successful Email Delivery

---

## 🚀 Deployment and Configuration

The Azure infrastructure was provisioned using Azure Portal and Azure Resource Manager deployment.

To reproduce the project, the following are required:

### Prerequisites

- Microsoft Azure account.
- Azure subscription with appropriate resource permissions.
- Azure Functions environment.
- Azure Communication Services resource.
- Verified email domain.
- Application Insights resource.

### Configuration

The application requires the appropriate Azure service configuration.

Sensitive values should be stored in environment variables or Azure Function App settings.

Example configuration placeholders:

```env
AZURE_COMMUNICATION_CONNECTION_STRING=<your-connection-string>
AZURE_EMAIL_SENDER=<verified-sender-address>
APPLICATIONINSIGHTS_CONNECTION_STRING=<your-insights-connection-string>
```

**Security:** Never commit actual connection strings, credentials, API keys, or other secrets to GitHub.

### Running the Project

The source-code execution instructions will be documented here once the application source code and its dependency configuration are published in this repository.

---

## 🎯 Learning Outcomes

This project provided practical exposure to:

- Cloud resource provisioning and management.
- Serverless application deployment.
- Event-driven system architecture.
- Cloud-based email communication.
- Domain verification and email authentication.
- Application monitoring and diagnostics.
- Kusto Query Language (KQL).
- Troubleshooting cloud application errors.
- Azure resource integration.

---

## 🔮 Future Enhancements

Potential improvements include:

- Implementing retry mechanisms for failed email deliveries.
- Adding dead-letter handling for unsuccessful event processing.
- Introducing message queues for improved reliability.
- Building an administrative dashboard.
- Adding email templates and notification personalization.
- Implementing authentication and authorization.
- Improving email deliverability and spam reputation.
- Adding automated deployment through GitHub Actions.

---

## 📚 References

- [Microsoft Azure Documentation](https://learn.microsoft.com/en-us/azure/)
- [Azure Functions Documentation](https://learn.microsoft.com/en-us/azure/azure-functions/)
- [Azure Communication Services Documentation](https://learn.microsoft.com/en-us/azure/communication-services/)
- [Azure Email Communication Services](https://learn.microsoft.com/en-us/azure/communication-services/concepts/email/email-overview)
- [Azure Application Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview)
- [Kusto Query Language Documentation](https://learn.microsoft.com/en-us/kusto/query/)

---

## 👨‍🎓 Author

**Atharvan Joshi**

UID: 23BCS12042

Bachelor of Engineering – Computer Science and Engineering

Chandigarh University

---

*Developed as part of Industrial Training, exploring cloud computing, serverless architecture, and event-driven application development using Microsoft Azure.*
