AWS Networking - VPC
---------------------

VPC = Large Network
Subnet = Smaller Network inside a VPC , One VPC can contain multiple subnets


Step 1 - ✅ Create VPC                 
Step 2 - ✅ Create Public Subnet       
Step 3 - ✅ Create Internet Gateway    
Step 4 - ✅ Attach IGW                 
Step 5 - ✅ Create Route Table         
Step 6 - ✅ Add Internet Route 0.0.0.0/0        
Step 7 - ✅ Associate Route Table      
Step 8 - ✅ Launch EC2                     
Step 9 - ✅ Instance Running           


VPC                 : My-VPC-01 
Subnet              : Public-Subnet-01 
Internet Gateway    : My-IGW-01 
Route Table         : My-Public-RT-01 
Public Route        : 0.0.0.0/0 → IGW 
Subnet Association  : Completed 
Public IP           : Enable 
Security Group      : launch-wizard-1 
SSH Rule            : Port 22 
Key Pair            : my-keypair-01 

✅ Create Custom VPC 
---------------------
Name: My-VPC-01
CIDR: 10.0.0.0/16

Activity Performed :
-------------------
Created a custom VPC named My-VPC-01.
Assigned the CIDR block 10.0.0.0/16.
Created a dedicated private network in AWS.
Avoided using the AWS Default VPC.

Any Challenge ?
AWS already had a Default VPC (172.31.0.0/16), so it was important to identify the difference between the Default VPC and the Custom VPC.

Understanding the CIDR :  What Does VPC CIDR 10.0.0.0/16 Mean? 
- It defines the IP address range available inside the VPC.
- The VPC can use IP addresses approximately ->  10.0.0.0 to 10.0.255.255

Why Did We Use /16?
A /16 CIDR provides a large address space and allows us to create multiple subnets within the same VPC.

VPC  : 10.0.0.0/16 (The VPC can contain multiple subnets such as) 
            |
            +-- Subnet 1 : 10.0.1.0/24
            +-- Subnet 2 : 10.0.2.0/24
            +-- Subnet 3 : 10.0.3.0/24

Example:

10.0.1.0/24 → Public-Subnet-01
10.0.2.0/24 → Private-Subnet-01
10.0.3.0/24 → Future Application Subnet

FYI : All these subnets can exist inside -> 10.0.0.0/16

What We Completed ?
✅ Created custom VPC My-VPC-01
✅ Assigned CIDR 10.0.0.0/16
✅ Created our own private AWS network
✅ Created a custom AWS network (VPC) with CIDR 10.0.0.0/16, which can host multiple public and private subnets for future resources.

✅ Create Public Subnet 
--------------------------

What is a Subnet?
-> A Subnet is a smaller network created inside a VPC. It helps organize resources into separate network segments.

Name  :  Public-Subnet-01
CIDR  :  10.0.1.0/24

Created a subnet inside My-VPC-01 to host AWS resources such as EC2 instances.
A subnet divides the VPC into smaller manageable network segments.

Challenge :  AWS suggested a default subnet range, but we manually selected  -  10.0.1.0/24

What Does CIDR 10.0.1.0/24 Mean?
It defines the IP address range available inside the subnet.
The subnet can use IP addresses from - 10.0.1.0 to 10.0.1.255
but AWS reserves a few IP addresses for internal use.

Why Did We Use /24?
A /24 subnet provides 256 IP addresses and is commonly used in network design.

Example:
10.0.1.0/24 → Public-Subnet-01
10.0.2.0/24 → Private-Subnet-01
10.0.3.0/24 → Future Application Subnet

FYI :All these subnets can exist inside 10.0.0.0/16

Relationship Between VPC and Subnet
------------------------------------
My-VPC-01 contains -> Public-Subnet-01
The subnet is part of the VPC and uses a portion of the VPC's IP address space.

Important Observation
Although the subnet is named -> Public-Subnet-01
It is not yet a true Public Subnet.

Reason:
No Internet Gateway route configured yet.
No Route Table association configured yet.
Internet connectivity will be enabled in later steps.

What We Completed?
--------------------
✅ Created subnet Public-Subnet-01
✅ Assigned CIDR 10.0.1.0/24
✅ Associated subnet with My-VPC-01
✅ Created the first network segment inside the VPC

✅ Create Internet Gateway (IGW) 
-----------------------------
Internet Gateway Name : My-IGW-01
Custom VPC Name       : My-VPC-01 (Created in Step 1)

Purpose :
Created an Internet Gateway to provide Internet connectivity for the custom VPC.
Allows resources inside the VPC to communicate with the Internet.
Required for hosting public-facing resources such as EC2 instances in a Public Subnet.

What We Did ?
Created Internet Gateway My-IGW-01.
Created it specifically for My-VPC-01.
Prepared the VPC for Internet access.

FYI : Important Understanding is Creating an Internet Gateway alone does not provide Internet access.

For Internet communication to work : 

The Internet Gateway must be attached to the VPC.
A Route Table must contain a route to the Internet Gateway.
The Route Table must be associated with the subnet.
Only then can traffic flow between the Internet and resources inside the VPC.

Challenge :
An Internet Gateway already existed for the AWS Default VPC.
Instead of using the Default VPC resources, a new Internet Gateway was created for the custom project environment.

✅ Attach Internet Gateway to VPC 
----------------------------------
Internet Gateway Name : My-IGW-01
Custom VPC Name       : My-VPC-01

Purpose :
Attach the Internet Gateway to the custom VPC so that the VPC can communicate with the Internet.
Without attaching the Internet Gateway, the VPC cannot use Internet connectivity even if an Internet Gateway exists.

Important Understanding
Creating an Internet Gateway is not enough.
The Internet Gateway must be attached to a VPC before it can be used.

After attachment:

Internet
↓

Internet Gateway (My-IGW-01)
↓
My-VPC-01

FYI : At this stage, Internet communication is still not fully functional because Route Table configuration has not yet been completed.

Challenge :
No major challenge in this step.
However, it was important to ensure that My-IGW-01 was attached to My-VPC-01 and not confused with the AWS Default VPC resources.


Attached Internet Gateway My-IGW-01

✅ Connected Internet Gateway to My-VPC-01
✅ Enabled the VPC to use Internet connectivity
✅ Prepared the environment for Route Table configuration in the next step

Points to Note : 
---------------
An Internet Gateway must be attached to a VPC before use.
One Internet Gateway can be attached to only one VPC at a time.
Attaching an Internet Gateway does not automatically make a subnet public.
Route Table configuration is still required.
Subnet association will be required in later steps.

✅ Create Route Table 
---------------------
Route Table Name  : My-Public-RT-01
Custom VPC Name   : My-VPC-01

Purpose:
Create a Route Table to define how network traffic should flow within and outside the VPC.
Create a Route Table to tell AWS where network traffic should go.

A Route Table acts like a Google Map for network traffic or A Route Table contains rules that determine where traffic should be routed.
It tells AWS 
			1) Traffic inside the VPC → Stay inside the VPC.
			2) Traffic going to the Internet → Go through the Internet Gateway.


Created Route Table My-Public-RT-01
Created it inside My-VPC-01
Prepared the Route Table for Internet routing configuration

Important Understanding :
After creation, the Route Table contained:
10.0.0.0/16 → local ->  This route was automatically created by AWS.

What Does This Route Mean?  
10.0.0.0/16 →  local
Meaning     →  All resources within the VPC can communicate with each other.

Example: 
---------
EC2-1 (10.0.1.10)
↓
EC2-2 (10.0.1.20)

Understanding the difference between a Router and a Route Table.
----------------------------------------------------------------
Router = Performs routing.
Route Table = Contains routing instructions used by the router.
A Route Table does not act as a Firewall.
A Route Table acts as a traffic director.
AWS automatically manages the Router.
We manually manage the Route Table.

Points to Note :
-----------------
Every VPC contains a Main Route Table created by AWS.
Custom Route Tables can be created based on project requirements.
AWS automatically creates the local route:
10.0.0.0/16 → local
At this stage, Internet access is not yet available.
Internet routing will be configured in the next step.

What We Completed?
✅ Created Route Table My-Public-RT-01 inside My-VPC-01
✅ Verified the default local route And prepared the Route Table for Internet routing.


✅ Add Internet Route 0.0.0.0/0  
----------------------------------
Route Table Name       : My-Public-RT-01
Internet Gateway Name  : My-IGW-01

Purpose :
----------
Add a route that allows traffic to reach the Internet through the Internet Gateway.
Without this route, AWS does not know where to send Internet-bound traffic.  

What We Did ?
Opened Route Table My-Public-RT-01
Edited Routes
Added Destination: 0.0.0.0/0
Selected Target: My-IGW-01
Saved the Route Table configuration.

Important Understanding

The route:

0.0.0.0/0 → My-IGW-01

means:

"Send all Internet traffic to the Internet Gateway."

What Does 0.0.0.0/0 Mean?

0.0.0.0/0 represents:

Any IP Address
Any Network
Anywhere on the Internet

Challenge :

Understanding the purpose of  0.0.0.0/0

Initially it looks like an IP address.
In reality, it represents all external destinations outside the VPC.

What We Completed ?
✅ Added Internet Route to Route Table
✅ Configured 0.0.0.0/0 → My-IGW-01
✅ Enabled Internet-bound traffic to use the Internet Gateway
✅ Prepared the Route Table for subnet association.

Points to Note :
-----------------
0.0.0.0/0 means "all destinations."
Internet traffic follows the route configured in the Route Table.
Without this route, the Internet Gateway cannot be used.
Creating and attaching an Internet Gateway alone is not sufficient.
Route Table configuration is required for Internet connectivity.
Subnet association is still required in the next step.

Current Traffic Flow
---------------------
Internet
↓
My-IGW-01

↓
My-Public-RT-01

↓
My-VPC-01

FYI: The subnet is still not Public at this stage because the Route Table has not yet been associated with the subnet. That happens in the next step.


✅Associate Route Table with Subnet
------------------------------------
Route Table Name  : My-Public-RT-01
Subnet Name       : Public-Subnet-01

Purpose :
Associate the Route Table with the subnet so that the subnet can use the routing rules defined in the Route Table.
Without this association, the subnet will not use our custom Route Table.

What We Did ?
Opened Route Table My-Public-RT-01
Navigated to Subnet Associations
Selected Public-Subnet-01
Associated the subnet with My-Public-RT-01
Saved the configuration
Important Understanding

Creating a Route Table is not enough.
Adding the Internet route is not enough.
The subnet must be associated with the Route Table before it can use the routing rules.

After association:

Public-Subnet-01

↓

My-Public-RT-01

↓

0.0.0.0/0 → My-IGW-01

↓

Internet

Why Is This Step Important?
-----------------------------
This is the step that made Public-Subnet-01 a Public Subnet.
A subnet is called Public when its Route Table contains -> 0.0.0.0/0 → Internet Gateway
and that Route Table is associated with the subnet.

A subnet is called Private when its Route Table does not contain -> 0.0.0.0/0 → Internet Gateway

Challenge: Initially, the subnet was associated with the VPC's Main Route Table.
We changed the association to My-Public-RT-01  -> so that our subnet could use the custom Internet routing configuration.

What We Completed ?
✅ Associated Route Table My-Public-RT-01
✅ Associated Subnet Public-Subnet-01
✅ Enabled the subnet to use custom routing rules
✅ Converted Public-Subnet-01 into a Public Subnet
✅ Completed the networking configuration required before launching EC2

Points to Note :
-----------------
Route Tables affect subnets, not individual EC2 instances.
A subnet can use only one Route Table at a time.
Route Table association is mandatory for routing to take effect.
This step completed the Public Subnet setup.
EC2 instances launched in this subnet can use the Route Table configuration.

Current Network Flow

Internet

↓

My-IGW-01

↓

My-Public-RT-01

↓

Public-Subnet-01

↓

Launch EC2 Instance (Next Step)

✅ Launch EC2 Instance
-----------------------

Instance Name	: My-Linux-Server-01
VPC Name	    : My-VPC-01
Subnet Name     : Public-Subnet-01

Purpose :

Launch an EC2 instance inside the custom VPC and Public Subnet.
This EC2 instance will act as a virtual server within the AWS environment.

What We Did ?
Navigated to the EC2 Console.
Selected Launch Instance.
Entered Instance Name as My-Linux-Server-01.
Selected Amazon Linux 2023 as the operating system.
Selected t3.micro instance type.
Selected My-VPC-01.
Selected Public-Subnet-01.
Created and selected a Key Pair (my-keypair-01).
Created the EC2 instance successfully.
Important Understanding

An EC2 instance is a virtual machine running inside a subnet.

Our EC2 was launched inside:

My-VPC-01

↓

Public-Subnet-01

FYI : By launching the EC2 inside the Public Subnet, it can later communicate with the Internet using the networking components we configured earlier.

Challenge : 
Initially, the EC2 launch wizard was pointing to the AWS Default VPC.
It was important to change:  Default VPC  → My-VPC-01  And  Default Subnet  ->  Public-Subnet-01

to ensure the instance was deployed in the custom project network.

What We Completed ?

✅ Created EC2 Instance My-Linux-Server-01
✅ Selected Amazon Linux 2023
✅ Selected t3.micro Instance Type
✅ Selected My-VPC-01
✅ Selected Public-Subnet-01
✅ Created Key Pair my-keypair-01
✅ Successfully launched the EC2 instance

Points to Note :
-----------------
EC2 stands for Elastic Compute Cloud.
EC2 is a virtual machine provided by AWS.
Every EC2 instance must be launched inside a VPC.
Every EC2 instance must belong to a subnet.
The subnet determines the networking behavior of the EC2 instance.
The EC2 instance is currently running inside the custom VPC and Public Subnet.
Current Network Flow

Internet

↓

My-IGW-01

↓

My-Public-RT-01

↓

Public-Subnet-01

↓

My-Linux-Server-01

Pending Tasks are 

⏳ Configure Security Group
⏳ Enable Public IP
⏳ Verify EC2 Details
⏳ Verify EBS Storage


✅ Configure Security Group
-----------------------------
Security Group Name  : launch-wizard-1
EC2 Instance         : My-Linux-Server-01

Purpose :
Configure firewall rules for the EC2 instance.
Security Groups control who can access the EC2 instance and which traffic is allowed.

What We Did ?
Created/used Security Group launch-wizard-1
Allowed SSH access on Port 22
Configured inbound rule for remote access to the server
Important Understanding

FYI : Security Group acts as an EC2 Firewall.

Security Group controls:
Inbound Traffic (Incoming)
Outbound Traffic (Outgoing)

Example:  SSH → Port 22 → Allowed

Challenge :
Understanding the difference between Route Table and Security Group.
Route Table = Controls Traffic Direction
Security Group = Controls Traffic Access

What We Completed ?
✅ Configured Security Group
✅ Allowed SSH Access
✅ Protected EC2 Instance using firewall rules

Points to Note :
Security Group is attached to EC2.
Security Group controls access to the server.

✅ Enable Public IP
--------------------
EC2 Instance : My-Linux-Server-01

Purpose :
Assign a Public IP so the EC2 instance can communicate with the Internet.

What We Did ?
Enabled Auto Assign Public IP during EC2 creation.
AWS assigned a Public IP to the EC2 instance.

Important Understanding
Public IP is used for Internet communication.
Private IP is used for communication inside the VPC.
Without a Public IP, Internet cannot directly reach the EC2 instance.

Challenge : Initially Public IP assignment was disabled.
Changed: Disable to Enable during EC2 creation.

What We Completed ?

✅ Enabled Public IP Assignment
✅ EC2 became Internet Accessible
✅ Enabled Remote Connectivity

Points to Note :
Public IP = Internet Communication
Private IP = Internal VPC Communication
Both IPs can exist on the same EC2 instance.

✅ Verify EC2 Details
----------------------

Instance Name: My-Linux-Server-01

Purpose :
Verify that the EC2 instance was launched successfully inside the custom AWS network.

Verification Results :

Instance Name : My-Linux-Server-01
Instance State : Running
VPC : My-VPC-01
Subnet : Public-Subnet-01
Private IP : 10.0.1.35
Public IP : 3.90.200.93

Important Understanding
Private IP is used within the VPC.
Public IP is used outside the VPC through the Internet.

What We Completed ?
✅ Verified EC2 Status
✅ Verified VPC Association
✅ Verified Subnet Association
✅ Verified Public and Private IP Assignment
✅ Confirmed successful deployment

Points to Note :
Every EC2 instance must belong to:
A VPC
A Subnet
A Security Group
The subnet determines the networking behavior of the EC2 instance.

✅ Verify EBS Storage
-------------------------

C2 Instance: My-Linux-Server-01

Purpose :
Verify the storage attached to the EC2 instance.

What We Did ?

Verified attached EBS Volume.
Verification Results
Volume Size : 8 GB
State : In-Use
Device Name : /dev/xvda

Important Understanding

EBS stands for Elastic Block Store.
EBS acts as the hard disk of an EC2 instance.

Without EBS:
Operating System cannot be installed.
Data cannot be stored.

What We Completed ?

✅ Verified EBS Volume Attachment
✅ Verified Volume Status
✅ Confirmed Storage Availability

Points to Note :
EBS = Virtual Hard Disk
EC2 = Virtual Server
EBS provides persistent storage for the EC2 instance.


AWS NETWORK PROJECT - 1 COMPLETED SUCCESSFULLY
-------------------------------------------------

Final Resources Created
------------------------

✅ VPC : My-VPC-01
✅ Public Subnet : Public-Subnet-01
✅ Internet Gateway : My-IGW-01
✅ Route Table : My-Public-RT-01
✅ Internet Route : 0.0.0.0/0 → My-IGW-01
✅ Route Table Association
✅ EC2 : My-Linux-Server-01
✅ Security Group : launch-wizard-1
✅ Public IP : 3.90.200.93
✅ Private IP : 10.0.1.35
✅ EBS Volume : 8 GB

Final Traffic Flow
--------------------

Internet

↓

Internet Gateway (My-IGW-01)

↓

Route Table (My-Public-RT-01)

↓

Public Subnet (Public-Subnet-01)

↓

Security Group

↓

EC2 (My-Linux-Server-01)

↓

EBS Storage

Key Learning :
---------------

VPC = Private Network
Subnet = Network inside a VPC
Internet Gateway = Internet Connectivity
Route Table = Traffic Direction Rules
Security Group = EC2 Firewall
EC2 = Virtual Machine
EBS = Virtual Hard Disk
Public IP = Internet Access
Private IP = Internal Communication
A subnet becomes Public when:
Internet Gateway is attached to the VPC
Route Table contains 0.0.0.0/0 → Internet Gateway
Route Table is associated with the subnet


✅ Access EC2 from Windows using PuTTY (Final Validation)
---------------------------------------------------------

Instance Name: My-Linux-Server-01

Public IP: 54.226.249.184
Login User: ec2-user
Key Pair: my-keypair-01.pem

Purpose :
Connect to the EC2 instance from a Windows machine using PuTTY and verify that the complete AWS networking setup is working successfully.

What We Did ?
Downloaded the AWS Key Pair my-keypair-01.pem.
Installed PuTTY and PuTTYgen.
Opened PuTTYgen.
Loaded my-keypair-01.pem.
Converted the PEM file to my-keypair-01.ppk.
Opened PuTTY.
Entered the Public IP 54.226.249.184.
Configured the login user as ec2-user.
Configured the private key file my-keypair-01.ppk.
Connected successfully to the EC2 instance.
Authentication Configuration in PuTTY
Opened PuTTY.
Entered Public IP: 54.226.249.184
Navigated to:  Connection ->  SSH  ->  Auth  ->  Credentials
Selected : my-keypair-01.ppk
Returned to Session and clicked Open.

Challenge :
Initial connection attempts failed with:
No supported authentication methods available

Root Cause:
AWS provides the key in .pem format.
PuTTY requires the key in .ppk format.
The private key was not configured correctly in PuTTY.

Resolution:
Loaded my-keypair-01.pem into PuTTYgen.
Generated my-keypair-01.ppk.
Configured the generated PPK file in PuTTY.
Reconnected successfully.
Verification Performed

Successfully authenticated using:
Authenticating with public key "imported-openssh-key"

Successfully logged in as:
ec2-user Executed: df -TH

Verified:
----------

Amazon Linux 2023 server running successfully.
Root filesystem mounted successfully.
EBS volume attached and accessible.

What We Completed ?

✅ Converted AWS PEM file to PPK format
✅ Configured SSH authentication in PuTTY
✅ Configured Auto-login username as ec2-user
✅ Connected using EC2 Public IP
✅ Successfully authenticated using AWS Key Pair
✅ Logged into Amazon Linux server
✅ Verified EBS Storage
✅ Verified end-to-end network connectivity

Points to Note :

AWS downloads Key Pairs in PEM format.
PuTTY uses PPK format.
PuTTYgen is used to convert PEM to PPK.
Security Group must allow Port 22 for SSH access.
Successful SSH login confirms that:
VPC is configured correctly
Public Subnet is configured correctly
Internet Gateway is working
Route Table is working
Security Group is working
Public IP is reachable
EC2 Instance is accessible

Enable DNS Hostnames ✅
-------------------------

Purpose:

Allow AWS to automatically generate Public DNS names for EC2 instances with Public IP addresses.

What We Did?

Enabled DNS Resolution.
Enabled DNS Hostnames.
Updated My-VPC-01 VPC settings.

What We Completed?

✅ Enabled DNS Resolution
✅ Enabled DNS Hostnames
✅ Prepared the VPC for Public DNS generation

Notes:

Public IP provides connectivity using an IP address.
Public DNS provides connectivity using a hostname.
Both point to the same EC2 instance.
Public DNS requires DNS Hostnames to be enabled at the VPC level.

Now go to EC2 → My-Linux-Server-01 → Details and check whether Public IPv4 DNS is populated. If not, stop/start the instance and check again.