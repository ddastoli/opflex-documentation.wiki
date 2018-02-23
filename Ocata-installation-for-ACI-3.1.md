## Note that this the supported OpenStack ACI plugin installation is documented on CCO: 
## https://www.cisco.com/c/en/us/support/cloud-systems-management/application-policy-infrastructure-controller-apic/tsd-products-support-series-home.html#OpenStack_Installation_Guides

## The following manual installation guide is only for labs and experimental with best effort support from Cisco.

Please follow these steps to install and configure opflex plugin on an existing openstack installation.

### Installation Steps
1. [Staging packages](https://github.com/ddastoli/opflex-documentation/wiki/Staging-Packages)
2. [Initial node preparation](https://github.com/ddastoli/opflex-documentation/wiki/Initial-node-preparation)
3. [Neutron/Controller node preparation](https://github.com/ddastoli/opflex-documentation/wiki/Neutron-install-ocata-3.1)
4. [Installing opflex agents](https://github.com/ddastoli/opflex-documentation/wiki/Compute-agents-3.1-secgrp)
5. [Configuring external connectivity](https://github.com/ddastoli/opflex-documentation/wiki/Configuring-External-Connectivity-in-Unified)

Once the installation is complete you may need to add the newly created VMM_Domain to the AAEP created for this openstack instance in ACI.