Voldemort has changed a lot since its last release around a year back. I've tried to document every new feature that we've added over the past one year along with the necessary upgrading that would be required to get this running. Some of them are massive changes and some are small. So it would be advisable to first test out all these changes in some sort of staging environment before pushing to your production Voldemort instances. 

# Read-only stores
We've tried to maintain backwards compatibility by supporting reading data in the old format ( http://project-voldemort.com/blog/2009/06/building-a-1-tb-data-cycle-at-linkedin-with-hadoop-and-project-voldemort/ ). But over the past one year we've tried to come up with better storage formats which would aid in rebalancing of data around. In the process we went through two iterations and have finally come up with a storage format which makes rebalancing easy. 

# Client side  


New features added 
a) Read-only stores
- Admin based swapper
- 
b) Hinted handoff

c) Server side transforms


d) Topology aware routing

e) Web Manager


f) New clients

g) Key distribution generator


h) Rebalancing

