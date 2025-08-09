### Colocation Data Center
Today, when deploying software to the cloud, organizations generally have three main options. Each deployment type places different responsibilities on the user:
* **Cloud vendors**
* **On-premises** data center.
* **Colocation**.

_Cloud vendors_ take full responsibility for the infrastructure needed to deploy an organization’s software. The organization only has to manage its source code, while the cloud vendor handles resource allocation, cloud security and privacy (e.g., IAM user management), security patches, global availability, guaranteed QoS, and many other operational aspects. Though they offer full offload of the operational burden of the organization software, organization often time have issue like : Compliance, Unexpected cost overruns, Vendor lock-in etc. Example of cloud vendor are: AWS, Azure, GCP etc.

In case of _On-premises_ data center – the organization owns and operates all hardware, networking, and infrastructure. It is fully responsible for power, cooling, physical security, hardware upgrades, software patching, and disaster recovery. While this option provides maximum control and customization, it also comes with high capital expenditures, ongoing maintenance costs, and staffing requirements.

In _Colocation_, the organization owns the servers and networking equipment but rents physical space, power, and network connectivity from a colocation provider. The provider manages the facility’s physical security, cooling, and redundant power systems, while the organization is responsible for maintaining and operating its own equipment. This option offers greater control than cloud services and reduces the overhead of running a private facility, but it still requires in-house expertise and on-site or remote hands for maintenance. _Equinix_, _Databank_  are few examples of _Colocation_ service provider.

Technically speaking, there’s no clear boundary when defining the scope of _colocation_, because _cloud vendors_ themselves operate a globally distributed network of colocation facilities to serve millions of users worldwide. These facilities host racks, GPU servers, and manage cooling systems to handle the heavy workloads running on that equipment. They are often referred to as distributed data centers. In this Wiki, _Datacenter_ and _Colocation_ are used interchangeably. 

### Colocation Hosting

