Use cases and scenarios that should be covered by automated tests will be gathered here. All test are supposed to be executed from a NETCONF client, via SSH/TLS to Netopeer2 and to Sysrepo.

### A) Basic data store manipulation

1. create leaf, verify that it was created by get-config, delete, verify that it was deleted (test all data types, edit-config to running, candidate + commit, merge + create)

1. create leaf-list nodes, verify that they were created, delete some of them, verify that the changes was correctly applied 

1. create nodes inside of a container, retrieve the content of the container, remove the whole container, verify the successful delete

1. create multiple list instances (with more than one key), retrieve all/particular/multiple matching one key predicate / list instances, delete a list instance, verify that it was deleted

1. combine multiple operation in one request (e.g. merge to create some nodes + delete some other)

1. replace operation to modify the content of a container

1. remove operation for non-existing leaf, leaf-list, list, presence container - no error should be created

1. create a list that contains a default node (do not explicitly create node), verify that default node was added. Test getting data using all possible with-defaults modes (`report-all`, `report-all-tagged`, `explicit`, `trim`) and verify that result is as expected.

1. test copy-config running->startup, startup->running, candidate->startup verify that copy was successful by get-config

1. test locking of each datastore. Write access from other sessions should be denied, until the lock is released / lock session closed / killed.

### B) Behavior with a subscribed application
1. test that verify and apply callbacks are called on commit (both VERIFY and APPLY events) for different types of subscriptions (different subtrees)

1. with multiple subscriptions with different priorities, test that callbacks are called in the correct order

1. with operational data provider subscribed, test that get-config returns no state data, get operation returns state and config data as well 

1. with multiple operational data providers subscribed, test that correct ones are asked for data using different get filter criteria

1. send a RPC/action from NC client, test that RPC/action is correctly delivered to the subscribed application

1. subscribe for event notifications in the NC client, generate a notification in sysrepo, test that a notification is correctly delivered to the subscribed application and to the NC client

1. test notification replay in NC client

### C) Error detection / recovery

1. try to create a list with a missing key - an error should be reported

1. delete operation for non existing leaf, leaf-list, list, presence container - expect an error

1. try operation create for already existing node - expect an error

1. try to create a list that violates when/must condition - expect an error

1. configuration data subscription returns an error from VERIFY callback - check that commit is correctly rolled back and ABORT callbacks are called

1. sysrepo daemon is restarted while a netconf session is still opened. Verify that error is detected and after reconnect the communication can continue.

1. data provider disconnects/reconnect while netconf server + sysrepo is running, verify that data can still be retrieved


### D) Access Control / NACM

1. with a user with limited privileges, test that get without filters successfully returns all data that the user can read, and omits all data they can not read

1. test reading from a module where the user does not have read access - expect an error

1. test writing to a module where the user does not have write access - expect an error

**(NACM tests TBD)**

### E) Performance

(by all tests except the first one, execution time should not contain the session creation/cleanup overhead - in other words, tests should be performed on previously opened NC session)

1. Measure time needed to open a NETCONF session

2. Measure time needed to get/set/delete a single config data leaf in the startup datastore 

3. Measure time needed to get/set/delete a config leaf in the startup datastore in batch (get-config/edit-config on large data set divided by number of affected leaves)

4. same as 2. but in running datastore with an application subscribed for change notifications

5. same as 3. but in running datastore with an application subscribed for change notifications

6.  Measure time needed to get a single state data leaf in the running datastore (using a data provider application)

7. Measure time needed to get a state data leaf from the running datastore in batch (get large data set & divide by number of leaves retrieved)