# Basic Employee Onboarding (AD)(RBAC)

## Problem Statement
NMG (Northstar Medical Group) has an Active Directory Environment that was managed by an MSP (Managed Service Provider) that ran IT operations for the company to keep track of user access. It became disorganized by the way how it was managed; Users had to get added or removed (depending on the situation) manually, randomly, at times have more permissions than they’re supposed to, and with zero structure or walkthrough, whether they are joining, transitioning roles, or leaving the company. Due to lack of structure after each change for the end user, it doesn’t get documented by the MSP techs, which increases risk for HIPPA compliance and can cost the company serious fines if it doesn’t meet infrastructure standards.

## Solution Overview
I solved the problem by creating an Active Directory domain, tied to the company “NMG.com”. I also created different OUs (Organization Units) for each department that NMG has (Finance, HR, IT, Operations) and included their respective security groups for each OUs implemented by RBAC (Role Based Access Control). I provisioned 15 user accounts to be added to the department tied to their attribute standards (Eg: Display Name “Mark Green”, SAMAccountName “mgreen” and UserPrincipalName “mgreen@NMG.com”) and role access using The Principle of Least Privilege. For example, Mark Green’s access who is an Operations employee would belong to the Operations OU and will be given the security group: Operations-Users.

 In this project, I was given a ticket scenario to complete which involves a new HR hire named “Jane Cooper” who started and wasn’t given the right access to her shared HR resources after she logs in. We found out later in the Active Directory that Jane was put in a different OU tied to Operations instead and was missing a security group membership. We ended up updating and adding new permissions for Jane to be tied to her HR role.


## Video Walkthrough
[Add your video walkthrough link placeholder here. You will record this tomorrow and update this link so visitors can see a live demonstration of your lab environment.]

## Tools Used
* Windows Server
* Active Directory Domain Services
* VirtualBox
* UTM
* RBAC
* GitHub

## Project Timeline
* Day 1: Domain creation and domain controller promotion
* Day 2: Organizational unit and security group design
* Day 3: User provisioning and RBAC implementation
* Day 4: Incident response and resolution (NMG-0047)
* Day 5: Documentation and case study packaging

## Key Accomplishments
* Built NMG.com domain from scratch using a Virtual Machine from a Windows Server.
* Designed department-based OU structure (Finance, HR, IT, Operations) and implemented RBAC with security groups mapped to each department.
* Provisioned 15 users by their attribute standards and when giving access tied to the Principle of Least Privilege.
* I diagnosed and resolved a multi-cause access issue (wrong OU + Missing group membership) and documented full incident resolution with root cause analysis.

