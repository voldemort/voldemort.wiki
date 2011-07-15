Voldemort has changed a lot since its last release around a year back. I've tried to document every new feature that we've added over the past one year along with the necessary upgrading that would be required to get this running. Some of them are massive changes and some are small. So it would be advisable to first test out all these changes in some sort of staging environment before pushing to your production Voldemort instances. 

<h2> Voldemort @ LinkedIn </h2>
- Multi-datacenters ( some mindblowing numbers )
- Many small clusters vs huge clusters
- Future of Voldemort

<h3> Read-only stores </h3>
We've tried to maintain backwards compatibility by supporting reading data in the old format ( http://project-voldemort.com/blog/2009/06/building-a-1-tb-data-cycle-at-linkedin-with-hadoop-and-project-voldemort/ ). But over the past one year we've iterated a lot on the storage format to aid rebalancing. In the process we went through two iterations and have finally come up with a storage format which makes rebalancing easy. More about this in the "New features" section.

The only change that will affect users upgrading from 0.81 to 0.90 is the directory structure of the stores. In the previous version we used to store the data in the format shown below. Every fetch and swap operation would go through the following steps
1) Fetch to a temporary folder
2) Start swap
     (a) Rename all version directories with incremented numbers
     (b) Move the temporary folder to version-0.

    my_store/
       version-0/
       version-1/

This had two problems (a) maintenance of the temporary space got out of control after the number of stores grew (b) Unintuitive and confused developers during development. To solve this problem we changed the fetch step to retrieve data into a new folder in the same "my_store" folder with a version number which increased. Also we added a symbolic link to point to the latest version serving the traffic. So the new data format looks as follows - 

    my_store/
       version-123/
       latest -> version-124/
       version-125/

Having chronologically increasing numbers allowed users to understand which version they are pushing. Also since the version number can be specified during the push, users can now specify timestamps and get their push history. 

To upgrade from the current version you'll need to do a rolling restart while running "./contrib/hadoop-store-builder/bin/grandfather-readonly.sh <current read-only data folder>" on every node. This scripts grandfathers the folder names and inverts the numbers. 

<h3> NIO changes </h3>
Over time we started facing a lot of problems with the old thread pool based 

<h1> New features added</h1> 

<h3> Read-only stores </h3>
- Admin based swapper

<h3> Hinted handoff</h3>

<h3> Server side transforms</h3>

<h3> Topology aware routing</h3>

<h3> Web Manager</h3>

<h3> New clients</h3>
- Python

- Ruby

<h3> Key distribution generator</h3>

<h3> Rebalancing</h3>

