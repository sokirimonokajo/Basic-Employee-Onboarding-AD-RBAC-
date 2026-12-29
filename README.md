# Basic Employee Onboarding (AD)(RBAC)

## Problem Statement
A fictional company named NMG (Northstar Medical Group) has an Active Directory Environment managed by an MSP (Managed Service Provider) ran IT operations to keep track of user access. It became disorganized by the way how it was managed as more users kept growing. Due to lack of structure after each change for the end user, doesn’t get documented properly, which increases risks for HIPPA compliance which will cost the company serious fines if it doesn’t meet infrastructure standards.

## Solution Overview
The solution contains building out a basic employee onboarding pipeline in Active Directory. I also created different OUs (Organization Units) for each department that NMG has and included their respective security groups for each OUs which are implemented by RBAC (Role Based Access Control). I provisioned 15 user accounts to be added to the department which they're also tied to their attribute standards (Eg: Display Name “Mark Green”, SAMAccountName “mgreen” and UserPrincipalName “mgreen@NMG.com”) and role access using The Principle of Least Privilege. I also simulated a mock ticket where a user was provisioned incorrect user access tied to their role.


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

