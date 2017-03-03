This is a general guide to the kinds of things that can go wrong, and how to solve them.

# GFS/SolrCloud DNS Related issues

For the cluster (GFS/Zookeeper/Solr) nodes in particular, the sequence in which nodes are provisioned, and how they determine what node they are in the sequence is slightly fragile.
Two key concepts to understand here is how nodes identify themselves, and how they determine whether their peers are online.
Each node queries DNS to see how many records exist for the service being created. EG: Zookeeper will look for zk prefixed records to determine what node number this instance should be on initial setup.
This can create problems if a deployment hasn't gone smoothly, and you're got records in DNS that don't need to be there. 
Under normal operation, nodes delete their associated DNS records when they're stopped so this numbering method isn't compromised. If you have a failed deployment, you may have lingering records that cause subsequent deploys to fail. EG: A node starts and thinks it's the last in the group. It tries to create a Gluster volume, be encounters errors with it's peers not being available. This is because an old record exists, and node one thinks it's node 2.

On initial setups the problem can be overcome by deleting DNS records, deleting the problem instances, as they will have the wrong node id, and starting the deployment over.

In established setups manual intervention is probably the best remedy. Simply identifying where the error is, and manually running that aspect of the setup. Once a cluster is provisioned, this is rarely if ever required.

# Manual instance provisioning

If you're creating instances manually for this stack, you need to fully provision NFS and Solr before creating any web nodes. If you stop the stack, you
need to restart in this order as well. NFS/Solr instance first, then web nodes once the "service" node is fully online and DNS resolving.
