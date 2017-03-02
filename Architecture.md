![alt text](https://raw.githubusercontent.com/wiki/DataShades/opswx-ckan-cookbook/Datashades_1702.png "Datashades Architecture")

#Key Design Features

* All data and files are stored on a separate EBS volume
* MySQL, Solr and Redis run on a single service node
* Drupal and CKAN run on a single web node
* DNS is provisioned via Route53 Hosted Zone
* Web nodes are expected to run in an AutoScaleGroup

#DNS Management

1. For every service running on a service node, that service node maintains the Route53 CNAME record. EG: devmysql.tld.com
2. Every DNS record is prefixed with the environment version. dev,uat,prod
3. The RDS endpoint has a CNAME record in the form of envpg.tld.com. EG: devpg.tld.com


