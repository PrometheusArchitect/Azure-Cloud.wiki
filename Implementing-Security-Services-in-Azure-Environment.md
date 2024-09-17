#### Background
A mid-sized manufacturing company, **TechManufacture Inc.**, is expanding its operations and integrating IoT devices to enhance production efficiency. With this expansion, the company faces increased security threats and needs to ensure robust security measures are in place.

#### Objectives
1. **Monitor threats by using sensors**.
2. **Enforce Azure Multi-Factor Authentication (MFA) based on a condition**.

#### Solution

**1. Monitoring Threats Using Sensors**

**Service Used: Microsoft Defender for Identities**

- **Implementation**: TechManufacture Inc. deployed Microsoft Defender for Identities (previously known as Azure Advanced threat protection) across its production facilities. Sensors were connected to Azure to monitor network traffic and device behavior.
- **Features**:
  - **Agentless Monitoring**: Continuous monitoring of IoT devices without the need for agents.
  - **Threat Detection**: Real-time detection of anomalies and potential threats.
  - **Vulnerability Management**: Identification and management of vulnerabilities in IoT devices.
- **Outcome**: The company achieved enhanced visibility into its IoT environment, allowing for proactive threat detection and mitigation. This led to a significant reduction in security incidents and improved overall security posture.

**2. Enforcing Azure Multi-Factor Authentication (MFA) Based on a Condition**

**Service Used: Azure Active Directory (Azure AD) Conditional Access**

- **Implementation**: Azure AD Conditional Access policies were configured to enforce MFA based on specific conditions such as user location and sign-in risk.
- **Features**:
  - **Conditional Access Policies**: Policies were set to require MFA for high-risk sign-ins or when users accessed sensitive applications from untrusted locations.
  - **User-Friendly**: Seamless integration with existing user workflows, minimizing disruption.
  - **Enhanced Security**: Additional layer of security ensuring that only authenticated users could access critical resources.
- **Outcome**: The implementation of Conditional Access policies significantly improved the security of user sign-ins. The company experienced fewer unauthorized access attempts and enhanced compliance with security regulations.

#### Conclusion
By leveraging **Microsoft Defender for Identities** and **Azure AD Conditional Access**, TechManufacture Inc. successfully enhanced its security posture. The company now enjoys robust threat monitoring and secure access controls, ensuring the safety and integrity of its operations.