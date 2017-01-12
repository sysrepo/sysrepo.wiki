Use cases and scenarios that should be covered by automated tests will be gathered here.

### A) Basic data store manipulation

1. create leaf, verify that it was created by get-config, delete, verify that it was deleted (test all data types, edit-config to running, candidate + commit, merge + create)

1. create leaf-list nodes, verify that they were created, delete some of them, verify that the changes was correctly applied 

1. create nodes inside of a container, retrieve the content of the container, remove the whole container, verify the successful delete

1. create multiple list instance (with more than one key), retrieve all/particular/multiple matching one key predicate/ list instances, delete a list instance, verify that it was deleted

1. combine multiple operation in one request (merge to create some nodes + delete some other)

1. replace operation to modify the content of a container

1. remove operation for non-existing leaf, leaf-list, list, presence container - no error should be created

1. create a list that contains a default node (do not explicitely create node), verify that default node was added 

1. test copy-config running->startup, startup->running, candidate->startup verify that copy was successfull by get-config

### B) Behavior with a subscribed application
1. test that verify and apply callbacks are called on commit

1. with data provider subscribed, test that get-config returns no state data, get operation returns state and config data as well 

### C) Error detection / recovery

1. try to create a list with a missing key - an error should be reported

1. delete operation for non existing leaf, leaf-list, list, presence container - expect an error

1. try operation create for already existing node - expect an error

1. try to create a list that violates when/must condition - expect an error

1. sysrepo daemon is restarted while a session is still opened. Verify that error is detected and after reconnect the communication can continue.

1. data provider disconnects/reconnect while netconf server + sysrepo is running verify that data can be retrieved


### D) Access Control / NACM

1. ...

### E) Performance

(by all tests except the first one, execution time should not contain the session creation/cleanup overhead - in other words, tests should be performed on previously opened NC session)

1. Measure time needed to open a NETCONF session

2. Measure time needed to get/set/delete a single config data leaf in the startup datastore 

3. Measure time needed to get/set/delete a config leaf in the startup datastore in batch (get-config/edit-config on large data set divided by number of affected leaves)

4. same as 2. but in running datastore with an application subscribed for change notifications

5. same as 3. but in running datastore with an application subscribed for change notifications

6.  Measure time needed to get a single state data leaf in the running datastore (using a data provider application)

7. Measure time needed to get a state data leaf from the running datastore in batch (get large data set & divide by number of leaves retrieved)