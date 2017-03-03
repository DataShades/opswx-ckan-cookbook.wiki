# opswx-ckan-cookbook

Author: shane.davis@linkdigital.com.au

Copyright 2016-2017 Datashades 

**Datashades OpsWorks Cookbook.**

**Latest**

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

