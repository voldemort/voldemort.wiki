Voldemort has changed a lot since its last release around a year back. I've tried to document every new feature that we've added over the past one year along with the necessary upgrading that would be required to get this running. Some of them are massive changes and some are small. So it would be advisable to first test out all these changes in some sort of staging environment before pushing to your production Voldemort instances. 

<h3> Read-only stores </h3>
We've tried to maintain backwards compatibility by supporting reading data in the old format ( http://project-voldemort.com/blog/2009/06/building-a-1-tb-data-cycle-at-linkedin-with-hadoop-and-project-voldemort/ ). But over the past one year we've iterated a lot on the storage format to aid rebalancing. In the process we went through two iterations and have finally come up with a storage format which makes rebalancing easy. More about this in the "New features" section.


<h3>Directory structure change</h3>
The first most important change we made to the read-only stores is the directory structure to store the static files. The old format was as follows : 
    
    my_store/
       version-0/
            0.data
            0.index
       version-1/
            0.data
            0.index

The process of updating to a newer version of data from Hadoop was initiated by a tool and would execute the following steps 

* Tool sends message to all nodes to fetch data from HDFS in parallel to some temporary directory
* All voldemort nodes fetch data from HDFS in parallel to some temporary directory
* Once all fetches are complete, tool tells all nodes to swap
* Swap on a single node is as follows 
    - Shutdown all files in version-0 ( which is the one serving the traffic )
    - Rename version-[n] to version-[n+1] and so on, till version-0 becomes version-1
    - Move the temporary directory to version-0
    - Open the files in version-0

This approach has a couple of problems - (a) Maintenance of the temporary folder can go out of control once we have too many stores. And debugging failures was tough since we didn't know exactly which temporary folder data would be stored in (b) Un-intuitive versioning format

So we decided to change this to a slightly different format. The new format is as follows 

      my_store/
          version-134/
             0.data
             0.index
          version-135/
             0.data
             0.index
          latest -> version-135

We completely reversed the number nomenclature. This way the user could mention a version number while pushing ( as long as its a number greater than the current latest ). So now the tool executes the following steps - 

* If user has specified version number, do necessary checks and create version-[no] folder, else just do version-[current_greatest + 1]. Start fetching to it...
* Once all fetches are done, tool tells all nodes to swap
* Swap on a single node is as follows 
    - Shut down the version directory pointed by latest symbolic link 
    - Change symbolic link to new folder
    - Open the files in the version directory pointed by symbolic links

So now my fetching to the same folder we are centralizing the location of data and making debugging easier. Also swapping is easier - a change in the symbolic link compared to multiple file renames. Finally having chronologically increasing numbers allowed users to understand which version they are pushing. Users can use this to push version = timestamps and get thereby get their push history. 

More details for upgrading is [here](https://github.com/voldemort/voldemort/wiki/Upgrading-from-0.81)

<h3>Better fetching / swap tool</h3>

The old fetch / swap tool would use talk over HTTP and send commands to a servlet running on Voldemort. We had two issues with this
a) In the case of fetch, a long running process, we'd sometime timeout and not even realize what happened ( while the server would still continue fetching )
b) No way of monitoring progress of fetch.

Since we had already planned to consolidate all our "administrative" operations to the admin service we decided to port this functionality over. Thus we have introduced the new "admin based fetch / swap tool" which has is more reliable and reports progress. 

You can run this using ./contrib/hadoop-store-builder/bin/swap-store.sh --admin [ commands ].

<h3> Automatic rollbacks </h3>

Also if you are power user of read-only stores you would have come across two failure scenarios which can be troublesome.

* During a swap on one of the nodes, if a swap fails on one node the rollback will take place, but other nodes will still be using the new version and need to be rolled back manually.
- If a fetch fails on one of the nodes ( thereby stopping further swaps ) , the other nodes still have a copy of the data ( using the new directory format shown above ).

Both of these problems have been solved in the new admin based tool where-in we automatically (a) rollback on other nodes as well (b) delete the redundant data pushed. To get access this look at [AdminStoreSwapper](http://project-voldemort.com/javadoc/all/voldemort/store/readonly/swapper/AdminStoreSwapper.html#AdminStoreSwapper%28voldemort.cluster.Cluster,%20java.util.concurrent.ExecutorService,%20voldemort.client.protocol.admin.AdminClient,%20long,%20boolean,%20boolean%29) class

<h3> Storage format change</h3>
- Diagram + motivation to try different storage formats
- Birthday paradox




To upgrade from the current version you'll need to do a rolling restart while running "./contrib/hadoop-store-builder/bin/grandfather-readonly.sh <current read-only data folder>" on every node. This scripts grandfathers the folder names and inverts the numbers. 

<h3> NIO changes </h3>
Over time we started facing a lot of problems with the old thread pool based 

<h1> New features added</h1> 

Following is a high level overview of all the new features that we've added to Voldemort. 

<h3> Read-only stores </h3>
For all read-only stores changes read [this](https://github.com/voldemort/voldemort/wiki/Voldemort-Read-only-stores) 

<h3> Hinted handoff</h3>

<h3> Server side transforms</h3>

<h3> Topology aware routing</h3>

<h3> Web Manager</h3>

<h3> New clients</h3>
- Python
- Ruby

<h3> Key distribution generator</h3>

<h3> Rebalancing</h3>

