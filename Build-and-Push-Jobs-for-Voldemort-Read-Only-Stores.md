# Introduction

We have been using the Build and Push Job at Linkedin to create Voldemort Read-Only stores from data present in sequence files/ Avro Container files on HDFS.

The VoldemortBuildAndPushJob will behave in the following way:

1.  Build an XML storeDef for your data (based off of the key and value metadata in your JsonSequenceFile/Avro on HDFS).
2.  Connect to push.cluster
3.  Get the storeDefs for all stores in the push.cluster
4.  Look through the storeDefs for a store with the same name as push.store.name. If one is found, validate that the storeDef in the cluster matches the storeDef for your data. If it doesn't, fail.
If no storeDef exists on the cluster that matches push.store.name, then add your storeDef to the cluster.
5.  Build the Voldemort store in Hadoop
6.  Push the Voldemort store to push.cluster

