### 1. sysrepocfg error: Cannot operate on the running datastore as there are no active subscriptions
Running datastore is by default disabled for all modules installed in sysrepo, which means that it does not contain any configuration in it and does not allow the users to commit any data into it. Only after an application managed by sysrepo starts and subscribes for changes in the datastore, subscribed subtrees are enabled in the running datastore and their data is copied form startup into running. 

There are two ways for solving the issue:
* **Modify the content of startup datastore** instead of running, e.g.: `sysrepocfg --datastore=startup ietf-interfaces`
* **Start the application that subscribes for changes in desired YANG module / subtree**. If there is no such application, an example application called `application_changes_example` can be used for this purpose. It takes one argument - name of the module where it subscribes, e.g.: `application_changes_example ietf-interfaces`. If there is any change within the specified module in the running datastore, the application would print out what has changed.

### 2. Error by processing of the subscribe request: Schema node "XYZ" not found
Most probably, you have changed your YANG models without reinstalling them. You need to run `sysrepoctl --uninstall` and `sysrepoctl --install` for all modified YANG models, since Sysrepo needs to re-run its static analysis & metadata generation of YANG models.

### 3. Can I get notifications about changes in candidate data store?
The aim of the notifications is to give application/plugin an ability to apply changes of its runnning configuration into its running state. The candidate datastore (from its [definition](https://tools.ietf.org/html/rfc6241#section-8.3.1)) is used to hold configuration data that can be manipulated without impacting the device's current configuration. This is the reason why there is no candidate notifications. Notifications are sent during commit process of candidate or running datastore and not earlier.