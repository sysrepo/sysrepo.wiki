### Long-term tasks that need to be done and there is no GitHub Issue associated with them

If you consider implementing any of these tasks, please write to sysrepo-devel@sysrepo.org first.

--
**1. Ability to subscribe to notifications as a verifier and validate the changes before they are committed**

Currently, applications are notified about the changes only AFTER the changes has been written into the datastore (post-commit). To correctly handle runtime errors, applications should be notified even before the changes are written into the datastore with the possibility for the application to return an error and cancel the commit.

_[planned to be addressed by core dev team in September 2016]_

--
**2. NACM (NETCONF Access Control Model)**

Sysrepo currently offers just module-level access control based on file permissions. NACM should be an optional (per session), "virtual" (since it won't prevent from accessing the data files directly) extension of the current access control mechanism.
See https://tools.ietf.org/html/rfc6536

--
**3. Confirmed commit / rollback support**

Add support for rollback of committed changes.
See https://tools.ietf.org/html/rfc6241#section-8.4

--
**4. XPath Processing Helpers**

Public helper API that would allow convenient XPath parsing (e.g. easy access to list keys) and building (e.g. build xpath form an array of nodes).

_[planned to be addressed by core dev team in September 2016]_

--
**5. Operational data push into datastore**

Some operational data is not changing very frequently (e.g. OS version). If there is a chance that these will be requested by management agents / clients frequently, it would be more efficient for managed application to push this data into the datastore rather then let the datastore to repeatedly ask for the same value.

--
**6. Sysrepo state data subsystem**

Sysrepo should expose some state data via `sysrepocfg` or `sysrepoctl`, or even as a separate YANG model. Examples of the state data to be exposed: list of active sessions, statistics, list of subscribed applications, list of loaded plugins, ...

--
**7. Performance / memory optimizations**

- **Thread Pool improvements**: dynamic thread pool size according to number of CPU cores and runtime requirements, use of a lock-less queue, handling simple requests (without the need of any IO/locks) from the main thread, possible polling for data in workers, not using thread pool in library mode

- **Data tree reuse**: maintain only single in-memory data tree if it is the same for multiple sessions, reuse already loaded data trees by copy-config

- **Eliminate unix-domain socket communication** - use shared memory for daemon and direct message passing for library mode

--
**8. Reduce the amount of required dependencies**

If possible, reduce dependencies on some libraries (or make them optional - allow other substitutes by wrapping them): libavl/libredblack, protobuf-c?, libev?