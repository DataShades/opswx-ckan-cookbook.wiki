#VPC Stack Parameter Details

The following provides some logic and reason for the parameters in the VPC template and how
they can be used.

##Dev VPC
Having a separate Development VPC with no network connectivity to UAT and Production significantly 
reduces the chances of code changes impacting the environments your end users are working with.
A Dev VPC allows you to emulate a final production environment, and identify potential networking issues
that might occur in your production stack.

##UAT VPC
Serves a similar purpose to the Dev VPC, except this VPC contains your user testing stack. UAT is often
a preproduction environment where changes and updates are tested and approved before being prodmoted to
production. UAT should be as closely matched to your production environment as possible.
It's often a good idea to keep your UAT data up to date with Production.

##Production VPC
This is a VPC that should have very limited access to a small number of trusted system admins. Unintentional
or accidental changes within this environment can have catostrophic effects for your application and it's resources.
Generally speaking, the AWS default VPC is ideal for Production. If however, you prefer to use a CIDR block other
than 172.31.0.0/16, this template provides a fast easy way to create your own custom Production VPC.

##AdminIPs
The primary purpose of Admin IPs is to lock down the availability of your VPC to a small number of known locations.
Your main Office IP, a Bastion host you have provisioned in the AWS Cloud elsewhere. Dev and UAT might always be
locked down to these IPs. Backend instances in your production stack can be locked down to this security group.

##Subnet Options
The rational behind subnet selection predominately revolved around instance reservations and subnet preferences.
In the first instance, restricting a VPC to availability zones (AZ)s with reservations within them ensure maximum cost efficency.
There are also some AZs where resources are constrained. The idea of selecting the order of subnets
ensures instances are provisioned in an AZ that you know you have reservations in. Occasionally, some instance types are 
constrained in certain AZs.
