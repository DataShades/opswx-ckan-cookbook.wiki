# Stack Provisioning

The [Datashades CloudFormation Templates](https://github.com/DataShades/ckan-aws-templates) provide two
stack types:

1. A straight [NFS CKAN stack](https://github.com/DataShades/ckan-aws-templates/blob/master/Datashades-OpsWorks-NFS-CKAN-Stack.json)
2. A [Drupal Frontend NFS CKAN stack](https://github.com/DataShades/ckan-aws-templates/blob/master/Datashades-OpsWorks-NFS-DrupalCKAN-Stack.json)

To simplify some of the VPC related options, it's recommended that you provision a [Datashades VPC](https://github.com/DataShades/ckan-aws-templates/blob/master/DataShades.VPCs.json) first.

From the AWS CloudFormation console, create a new stack, and upload the template you'd like to use.

## VPC Stack Parameters

Detailed explanations of the following parameters are provided in VPC Stack Parameter Details.

**VPCPrefix**:  
A simple identifier for all resources belonging to this stack. EG: CKAN would name your dev VPC DEV-CKAN-VPC

**AdminIpQty,AdminIps**:   
An admin security group is created with the VPC, to limit network traffic. You can provide up to 4 IP addresses that all traffic is permitted from.  

**SubnetQty,SubnetAZs**:  
Allows you to select what subnets to provision with the VPC. You MUST select the same number of subnets as the quantity indicated.  

**Dev,UAT,Prod Options**:  
The template allows three different VPCs to be provisioned, for development, user acceptance testing and production.  
It's recommended that preprod VPCs, Dev and UAT, are provisioned together, and production separately. A three have similar options:  

***InclDev, InclUAT, InclProd***:  
Determines whether a VPC for the given environment should be provisioned.

***DevCIDR, UATCIDR, ProdCIDR***:  
Define the CIDR block the VPC will use. EG: 172.20.0.0/16
***DevSubnetCIDRs, UATSubnetCIDRs, ProdSubnetCIDRs***:  
Comma delimited list of subnet CIDR blocks. EG: 172.20.0.0/24,172.20.16.0/24,172.20.32.0/24.  
**IMPORTANT**: If you selected three subnets, you need three CIDR blocks or stack creation will fail.

## Drupal CKAN NFS Stack Parameters

###OpsWorks Custom Cookbook

**CookbookURL**:  
URL for OpsWorks Cookbook. Default: Public Datashades Cookbook.  

**CookbookSSHKey**:  
Only required if using a private repo that uses a Deploy key  

**CookbookRevision**:  
Repo branch to check cookbook out from.

###OpsWorks Stack Details
**CreateServiceRole**:  
Whether or not to create an OpsWorks Service Role specifically for this stack (recommended yes)

**StackVersion**:  
Select whether the stack is dev, uat, prod or preprod.

**StackTLD**:  
Top level domain for stack - used for internal DNS

**CreateTLD**:  
Whether or not a Route53 Hosted zone needs to be created. The TLD must exist in Route53 as a hosted zone for provisioning to succeed.

**CreateInstances**:  
Whether or not to provision instances with the OpsWorks stack. (Highly Recommended yes but turn rollback on failure off in CloudFormation options)

**InstancesTemplate**:  
S3 Bucket location where CloudFormation template for instances resides. (Default value recommended)

**CreateExtensions**:  
Whether or not to provision CKAN Extensions with the stack. Not recommended as extension setup often fails due to upstream issues, and are easily added
afterwards using the default extensions template.

**ExtensionsTemplate**:  
S3 Bucket location where CloudFormation template for CKAN extensions reside. (Default value recommended)

**NFSEC2Size**:  
Preferred instance size for NFS instance. Small is fine for preprod. Mediums are usually sufficient for most Production stacks.

**WebEC2Size**:  
Preferred instance size for Web instances. Small is fine for preprod. Mediums are usually sufficient for most Production stacks. 
Large is recommended for stacks likely to have high request counts or heavy traffic.

**RDSSize**:  
Preferred instance size for RDS instance. Small is fine for preprod. Mediums are usually sufficient for most Production stacks.

**DefaultEC2Key**:  
An AWS EC2 key that will always permit ssh access to instances as the ec2-user.

**AdminUserGroup**:  
The linux group admin users should belong to. 

**AdminPubKeyBucket**:  
An S3 bucket location that contains the public keys of your sysadmins. Read the detailed parameter notes for an in-depth description.

**StackVPC**:  
The VPC that the OpsWorks stack instances should be provisioned in.

**PrimarySubnet**:  
The primary subnet within the selected VPC you want master failover nodes provisioned to.

**SecondarySubnet**:  
The secondary subnet within the selected VPC you want HA/standby nodes provisioned to.

**AdminSG**:  
This refers to the security group created by the VPC template that contains IP addresses for your admins. It can be any SecGrp, but
must include a rule for all traffic to the local CIDR in order for provisioning to succeed.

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
URL for Solr zip archive. Always check the default, as the version changes occasionally.

**CKANSource**:  
URL for CKAN zip archive. The default is fairly stable and reliable.

**DrupalSource** (Drupal-CKAN Template Only):  
URL for Drupal 7 zip archive. Always check for the latest version. The cookbook requires Drupal 7.

###Optional Monitoring

**IcingaMaster**:  
A Record or CNAME of your Icinga2 monitoring host if you want an Icinga2 client installed onto the instances.

**IcingaPW**:  
The API key of you Icinga2 monitoring host if you want an Icinga2 client installed onto the instances.

**SentryURL**:  
The client URL for your Sentry monitoring if you want Sentry monitoring provisioned onto your instances.

# Provisioing Process

The following is an outline of what actually gets provisioned with the above stacks.

At a minimum an RDS instance of the instance type you selected is provisioned.  
An AWS OpsWorks stack is provisioned with the following layers:

* Solr Layer
* NFS Layer
* Redis Layer
* CKAN Web Layer

The Drupal CKAN template additionally provisions:

* Drupal DB Layer
* Drupal Web Layer

If you elected to provisioned instances, which is a good idea for first builds, then:

* 1 x Service instance that belongs to the NFS, Solr and Redis layers. For Drupal it will also belong to the Drupal DB layer
* 1 x Web instance that belongs to the CKAN Web Layer, and Drupal Web layer if the Drupal template was used.

##OpsWorks Setup recipes

Basic low level packages and configuration is provisioned during OpsWorks setup.

Default set up on all instances:

* Set timezone to ```default['datashades']['timezone']``` defined in ```attributes/default.rb```
* Enable EPEL
* Install ```'yum-cron', 'clamav', 'gcc', 'jq', 'icinga2', 'nagios-plugins-all'```
* Enable ```yum-cron``` with updates to be applied
* Enable Nano colour formatting
* Create ```/etc/awszoneid``` with Route53 Hosted Zone ID of TLD
* Create ```/sbin/checkdns``` helper script
* Create ```/etc/cron.daily/manageadmins``` admin user automation script
* Run ```/etc/cron.daily/manageadmins``` to create sysadmin linux user accounts with sudo ability

###NFS, Redis, Solr Setup

Where service-name is NFS, Solr or Redis:
* Create entry in ```/etc/hostnames``` so service-name CNAME record is created in TLD Hosted Zone
* Create ```/sbin/updatedns``` helper script to create DNS records in Route53 Hosted Zone
* Create service-name CNAME record in hosted zone using ```/sbin/updatedns```

##NFS Setup

* Creates daily cron script to backup data volume with 30 day retention using AWS ebs snapshots
* Creates monthly cron script to backup data volume monthly with infinite monthly retention using AWS ebs snapshots
* Tags data volume for easy identification
* Creates ```/usr/local/bin/listhosts``` helper script so ssh users can list stack instances from command line.

###CKAN Web Setup

* Create ```/sbin/updateasg``` helper script
* Install ```['datashades']['ckan_web']['packages']```
* Install ```nginx``` via ```datashades::nginx-setup```
* Setup connections to NFS for shared content and logs via ```datashades::ckanweb-nfs-setup```
* Change Apache default port to listening port to 8000
* Enable Apache service on instance start
* Create CKAN linux user and group
* Make CKAN home directory readable by Apache
* Create CKAN app location ```/usr/lib/ckan/default```
* Create Python Virtual Environment for CKAN
* Create CKAN default etc directory and symlink to it ```/etc/ckan/default``` = ```/usr/lib/ckan/default/etc```

##Drupal DB Setup

* Install ```mysql``` via ```datashades::mysql-setup```

##Drupal Web Setup

* Install ```['datashades']['drupal_web']['packages']```
* Install ```nginx``` via ```datashades::nginx-setup```
* Setup connections to NFS for shared content and logs via ```datashades::ckanweb-nfs-setup```

##OpsWorks Deploy recipes

Most of the really heavy lifting and application provisioning occurs during the deploy phase. Read failure logs
carefully if initial setup fails to determine what went wrong. Incorrect source URLs, or unavailable packages
are fairly common issues, and usually easily fixed.

###NFS Deploy

* Creates and exports ```/data/nfs``` directories for ```logs``` and ```shared_content``` via NFS service
* Enables NFS on boot, and restarts NFS so exports are enabled
* Performs Incinga2 deployment if Icinga2 API password provided via OpsWorks stack custom json parameter ```['datashades']['icinga']['password']```

###Icinga Deploy

* Registers host with Icinga2 master using API key to obtain host certificates

###Solr Deploy

* Downloads Solr archive from Source URL
* Creates solr linux user and group
* Performs Solr install using downloaded archive
* Moves solr config directory from /var/solr to /data/solr and symlinks /var/solr to /data/solr
* Enables Solr on boot and starts Solr service
* Deploys CKAN Solr core via ```datashades::solr-deploycore```

###Redis Deploy

* Enables ```redis``` on boot and starts ```redis``` service.

###DrupalDB Deploy
 
* Initialises MySQL via ```datashades::mysql-deploy```
* Creates a MySQL database for Drupal if not already present 
* Provisions access to Drupal DB for drupal_dba user using ```['datashades']['mysql']['userpw']``` defined in stack custom json.

###MySQL Deploy

* Enables ```mysqld``` on boot and starts MySQL service
* Initialises MySQL if required and moves /var/lib/mysql to /data/mysql with symlink from /var/lib/mysql to /data/mysql
* Drops test DB and sets MySQL root password if initial deploy

###CKAN Web Deploy

* Creates NGINX endpoint for CKAN. / for CKAN only. /data for Drupal-CKAN installs
* Creates NGINX config file for CKAN
* Creates shared site directories on NFS mount
* Downloads and installs CKAN if required
* Installs Raven for Sentry unless already present
* Installs CKAN extensions if OpsWorks Stack Application definitions exist for CKAN Extesnions
* Creates CKAN Admin user if ```ckan_admin.log``` not present in ```/var/shared_content/.../private``` folder

###Drupal Web Deploy

* Installs an existing Drupal 7 site if a git repo URL is provided
* Installs a new Drupal 7 site if a zip archive URL is provided
* Creates NGINX conf file for Drupal
* Creates NFS shared directories for Drupal 7 
* Links Drupal ```sites/default/files``` to shared_content folder on NFS so files are shared across web nodes via NFS
* Installs drush
* Performs drush site-install if ```sites/default/siteinstalled``` not present in Drupal folder






