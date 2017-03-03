#Stack Parameter Details

The following provides some logic and reason for the parameters in the Drupal-CKAN and CKAN templates and how
they can be used.

##OpsWorks Custom Cookbook

The default values for *CookbookURL*, *CookbookSSHKey* and *CookbookRevision* are defined for the public OpsWorks Cookbook.
For our own internal development and testing however, we use a copy of the public Cookbook. These parameters allow you to use
your own unique copy of the cookbook as well.

##OpsWorks Stack Details

**CreateServiceRole**:  
If you've never provisioned an OpsWorks stack, the AWS default service role won't exist, and stack creation will fail.
Opting to create a service role as part of the provisioning process further simplifies stack provisioning.
If you provision a service role with the stack, it won't be deleted with the stack. Remember to manually remove unwanted service roles separately.
In certain conditions, when stacks were deleted, extra instances within the OpsWorks stack became stuck because the service role was gone,
stack deletion failed, and there was no way of cleaning up.

**StackVersion**:  
Production environments provision a MultiAZ RDS. Non prod stacks use SingleAZ.
 
**StackTLD**:  
This is a fairly important aspect of the stack, and requires a Route53 Hosted Zone.  
The hostnames for service nodes is made up of: 

* environment version
* service role
* top level domain

At Link, we have an internal tld links.com.au. We create a subdomain for clients and projects. IE: client.links.com.au  
When Datashades service instances are created, they register CNAMEs for each service role.  
EG: devmysql.client.links.com.au, devsolr.client.links.com.au etc
All a sysadmin has to remember is what client environment they're using, and what service role they need to ssh into.

**CreateTLD**:  
If you don't have a TLD for the stack already, the template will create the Route53 Hosted Zone for you.

**CreateInstances**:  
If trying this template for the first time, we strongly recommend creating the instances, as they get created in the right order.  
If you're provisioning instances manually, always get the service node with NFS and Solr running and resolving first, then provision
the web nodes.

**InstancesTemplate**:  
S3 Bucket location where CloudFormation template for instances resides.

**CreateExtensions**, **ExtensionsTemplate**:  
Whether or not to provision CKAN Extensions with the stack.  
We often encounter situations where stack create fails because an extension fails to install correctly. More often than not
something has occurred upstream.
The default extensions template we provide is very Australian orientated. If you're running CKAN anywhere else, those extensions 
probably won't suit your needs. Hence the ability to provide your own extension URL.  
Another possibility this allows, is having separate templates for individual clients, divisions etc.

**NFSEC2Size**:  
Preferred instance size for NFS instance. Small is fine for preprod. Mediums are usually sufficient for most Production stacks.

**WebEC2Size**:  
Preferred instance size for Web instances. Small is fine for preprod. Mediums are usually sufficient for most Production stacks. 
Large is recommended for stacks likely to have high request counts or heavy traffic.

**RDSSize**:  
Preferred instance size for RDS instance. Small is fine for preprod. Mediums are usually sufficient for most Production stacks.

**DefaultEC2Key**:  
An AWS EC2 key that will always permit ssh access to instances as the ec2-user.

**AdminUserGroup**, **AdminPubKeyBucket**:  

These two parameters are used for a daily cron job that inspects the Public Key Bucket for ssh keys, and creates a user account
for any keys that are found there.
The idea of this approach, is that it makes identifiable ssh user management extremely simple. When staff leave your organisation,
you simply delete their public key from the bucket. When new staff join, you drop their public key into the bucket and within
24 hours, all instances have a linux user account for that staff member.
OpsWorks itself does provide user management, however, if you run a lot of stacks in a lot of different AWS accounts, global key
management is still an issue. With this approach, it's completely automated.  
Each public key should be named username.pub. The user account with be username.
 
**StackVPC**, **PrimarySubnet**, **SecondarySubnet**:  
The VPC that the OpsWorks stack instances should be provisioned in.
The Primary and Secondary subnets must belong to the VPC you selected.  
The Primary and Secondary subnets are part of a design for master service nodes and secondary fail-overs.  
When we were provisioning ZooKeeper and SolrCloud, they essentially require two static hosts as peers. In
future builds we may well drop these two parameters as they veer off the AWS best practice path a little and
don't fit regions with more than 2 AZs well. 

**AdminSG**:  
The main idea of the Admin security group is having a set of static IPs for your office etc that environments are
locked down to. For preprod environments this is particularly relevant as the sites are usually not for public consumption.
For production sites, the AdminSG ensures sysadmins can always access instances no matter what. IE: Web nodes are usually
only accessible via an ELB on HTTP/S ports. There are circumstances where an admin needs fast direct access to the instance.
The AdminSG provides that access.

###Drupal Options (Drupal-CKAN Template only)

**DrupalAdminPW**:  
Drupal is provisioned with an admin user called admin. You provide a secure password.

**MySQLRootPassword**:  
A secure password for the MySQL root user.

**MySQLUserPassword**:  
A secure password for the drupal_dba user that Drupal uses to access it's database. 

###CKAN Options

**DataVolSize**:  
Size in GB you want the volume size for RDS data, and size of data volume for NFS.

**PGDBPassword**:  
Master password for RDS Postgres superuser. The super user name is pg_dba. You provide a secure password.

**CKANAdminPW**:  
CKAN is provisioned with an admin user called superadmin. You provide a secure password.

**CKANAdminEmail**:  
Email address for the CKAN admin user.

###Application Sources

**SolrSource**:  
The default for this parameter is an Australian Apache mirror. You're likely to want to use a mirror closer to your region.
With mirrors in particular, versus archives, the version changes often enough for checking to be necessary. Stack creation will
fail if the Solr archive isn't available.

**CKANSource**:  
URL for CKAN zip archive. The default is fairly stable and reliable.

**DrupalSource** (Drupal-CKAN Template Only):  
URL for Drupal 7 zip archive. Always check for the latest version. The cookbook requires Drupal 7.

###Optional Monitoring

All the Link Enterprise builds have monitoring incorporated as part of the build. Icinga2 is a fork of Nagios and
has proven to be a very effective and reliable monitoring system. Likewise, Sentry is extremely good for monitoring
python errors.
If you don't provide any parameters for these, only the base clients will be provisioned with no configuration.

**IcingaMaster**:  
A Record or CNAME of your Icinga2 monitoring host if you want an Icinga2 client installed onto the instances.

**IcingaPW**:  
The API key of you Icinga2 monitoring host if you want an Icinga2 client installed onto the instances.

**SentryURL**:  
The client URL for your Sentry monitoring if you want Sentry monitoring provisioned onto your instances.

