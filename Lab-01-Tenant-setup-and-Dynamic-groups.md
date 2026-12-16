
Lab 01: Tenant Setup, Auto-Enrollment & Dynamic Device Groups

Business Objective:

Establish a cloud-native identity and endpoint management foundation using Microsoft Entra ID and Microsoft Intune. Automate license provisioning, enable automatic MDM enrollment for Windows endpoints, and build rule-based dynamic groups to eliminate manual device administration.

What I Built & How It Works

1. Test User Accounts & Licensing

• Action: Created two non-admin test accounts (Alex Mercer as a Standard User and Sam Taylor as a Help Desk Technician) in the Microsoft 365 admin center and assigned Microsoft 365 Business Premium licenses to each.

<img width="876" height="467" alt="image" src="https://github.com/user-attachments/assets/76070db3-c911-46e3-8bb3-360bf8d0e7ec" />


• Why It Matters: Testing policies with standard user accounts prevents Global Administrator bypasses and simulates real employee and support workflows safely.

2. MDM Automatic Enrollment

• Action: Enabled MDM user scope = All under Intune Admin Center > Devices > Enrollment > Automatic Enrollment.

<img width="947" height="492" alt="image" src="https://github.com/user-attachments/assets/b52abc0c-4799-41a8-8f73-b61a739e8fe7" />


• Why It Matters: Connects Microsoft Entra ID authentication directly to Microsoft Intune so that any Windows endpoint joined by a licensed user automatically enrolls into MDM management without manual setup.

3. Dynamic Device Security Group

• Action: Created a dynamic security group named All-Windows-Corporate-Devices in Microsoft Entra ID using the following membership query:text
(device.deviceOSType -eq "Windows")

Steps:

1. Open a new tab and go to the Microsoft Entra admin center (https://microsoft.com).
2. On the left menu, click Identity > Groups > All groups.
3. Click New group at the top.
4. Fill in these exact settings:
	• Group type: Security
	• Group name: All-Windows-Corporate-Devices
	• Membership type: Change from Assigned to Dynamic Device.
5. Click the blue link Add dynamic query.
6. In the Rule syntax section on the right, click Edit, paste this exact line into the box, and click OK:
<img width="718" height="452" alt="image" src="https://github.com/user-attachments/assets/70065659-efac-4b83-a89f-8e2bf5affd12" />

• Why It Matters: Automatically detects and groups all Windows endpoints upon enrollment, ensuring configuration profiles, compliance rules, and applications apply consistently at scale.

