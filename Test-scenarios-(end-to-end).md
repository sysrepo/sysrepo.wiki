Use cases and scenarios that should be covered by automated tests will be gathered here.

### Basic data store manipulation

* create leaf, verify that it was created by get-config, delete, verify that it was deleted (test all data types, edit-config to running, candidate + commit)

* create leaf-list nodes, verify that they were created, delete some of them, verify that the changes was correctly applied 

* create nodes inside of a container, retrieve the content of the container, remove the whole container, verify the successful delete

* create multiple list instance (with more than one key), retrieve all/particular/multiple matching one key predicate/ list instances, delete a list instance, verify that it was deleted

* combine multiple operation in one request (merge to create some nodes + delete some other)

* replace, create, remove operation 


### Behavior with a subscribed application
* ...

### Error detection / recovery

* try to create a list with a missing key - an error should be reported

* sysrepo daemon is restarted while a session is still opened. Verify that error is detected and after reconnect the communication can continue.


