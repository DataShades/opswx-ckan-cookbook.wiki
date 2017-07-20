# opswx-ckan-cookbook

Author: shane.davis@linkdigital.com.au

Copyright 2016-2017 Datashades 

**Datashades OpsWorks Cookbook.**

**Latest**

July 2017

With the availability of AWS Elastic File Store (EFS), NFS has been replaced in v1.2.0 with EFS. With this change in place, it's technically possible to run Solr on the web nodes, with one active node, using Route53, and several passive nodes. Likewise redis could be replaced with AWS redis, or simply moved to the web nodes so a service node isn't required at all.

One issue with AWS Health checks, for Route53 in particular, is that the check point must be publicly accessible for health checks to work. The required solution to maintain security is to create a custom health check so Solr can stay behind the firewall, and still provide health checks for fail over.

Another recommendation for the stack is using CloudFormation cross references, introduced late 2016, instead of nesting. This could also lead to simpler templates that can be layered.  

March 2017

This cookbook originally provisioned a GFS, SolrCloud CKAN stack to provide HA capabilities. What we found in practise on large data platforms is that
neither of these services provided the robustness we were seeking, and if anything, just made the stack more complex and fragile.

As a result we've switched back to the true and tested NFS,Solr combination that have been rock solid over the years. Technically there is a single point
of failure, but this is overcome by using AWS Elastic File Store in regions it's supported. On the whole, we've had very few NFS/Solr failures. On that
basis it's a reasonably safe approach even for sites that need good availability.

Provisioning in this version is significantly better. An optional Drupal layer has been provided to allow a CMS based front-end for the data platform.
The detailed documentation within this wiki will provide in-depth information on using the cookbook, and the CloudFormation templates that make the stack a near
single click deployment.
 
**Features:**

* Single click Enterprise grade CKAN deployment
* HA DB, Solr and Web nodes.
* AWS RDS for Postgres

Please see https://github.com/DataShades/ckan-aws-templates/blob/master/README.md for a broader understanding of
how this cookbook should be used.

Even without the OpsWorks stack, it's anticipated that the recipes alone should provide great insights into deploying
a highly available, scalable CKAN stack. Given that OpsWorks uses Chef Ruby scripts, it wouldn't be overly difficult to
port the cookbook to Ansible or Puppet.

**Assumptions:**

The single biggest assumption of these recipes is that you're provisioning AWS Linux AMIs. Whereas we're acutely aware
there are many Ubuntu, and other distro fans out there, I personally made a deliberate design choice to implement this
project in more of a "Cupertino" ,fixed hardware, fixed software, that just works (mostly) type of approach. That versus the
argueably more "Redmond" approach of lets try to cater for everyone, and in so doing have a less than stellar hit rate.

In far more practical terms, keeping things as simple as possible makes them far more readable, adaptable and maintainable over the long term.
I fully accept more than a few might totally disagree with this approach, but that's why we build and improve.

