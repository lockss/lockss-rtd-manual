=============
Release Notes
=============

.. COMMENT RELEASEDATE

.. _latest:

-------------------
LOCKSS 2.0.93-beta2
-------------------

:Released: 2026-12-08

LOCKSS 2.0.93-beta2 is a bugfix release of LOCKSS 2.0-beta2, focused on migration performance and correctness.

.. rubric:: Release Notes

*  **Repository**

   *  The ``/payload`` endpoint no longer requires the ``includeContent=always`` parameter.

   *  Numerous performance improvements and fixes to the Artifact Index database.

   *  Reindexing requested or required at startup (rare) is faster thanks to threading.

   *  Conflicts encountered during reindexing (duplicate artifacts in WARC files) are now reported, and resolved in a predictable manner, controllable with ``org.lockss.repo.index.reindex.versionConflictResolution``.

   *  Reindexing can be safely aborted and restarted.

   *  Transient errors in the indexing (``finishBulk``) step during migration are handled more cleanly and retried.

   *  AU size data could be wrong after a reindex.

   *  The list of available cryptographic algorithms returned from the ``/checksumalgorithms`` endpoint is now complete at startup.

*  **Installer**

   *  ``upgrade-to-beta2`` fixes the problem where persistent volume mounts were not properly updated during an upgrade from an interim 2.0.90-beta2 installation.

*  **Security**

   *  The ``lockss-spring`` based Docker image used by LOCKSS components is upgraded to Eclipse Temurin 17.0.21.1, which is fixed with respect to :doc:`lockss-portal:security/cve-2026-114938`.


*  **Miscellaneous**

   *  Performance improvements in AU state storage thanks to fine-grained locks.

   *  Named AUs are better integrated. In particular, they can be added from the UI like regular AUs.

   * HashCUS no longer erroneously stores, nor accesses an existing, local hash.

   *  A new ``ArticleCountChanged`` alert is raised when a full AU metadata reindex changes an AU's article count.

   *  HTTP 308 response was not recognized by the proxy as a redirect.

   *  The Jetty version number is now suppressed in all responses.

.. rubric:: Component Versions

LOCKSS 2.0.93-beta2 consists of a configurable set of the following components:

*  `LOCKSS Installer <https://github.com/lockss/lockss-installer>`_ version 2.0.93-beta2

*  `LOCKSS Repository Service <https://github.com/lockss/laaws-repository-service>`_ version 2.16.1

*  `LOCKSS Configuration Service <https://github.com/lockss/laaws-configservice>`_ version 2.10.1

*  `LOCKSS Poller Service <https://github.com/lockss/laaws-poller>`_ version 2.8.1

*  `LOCKSS Crawler Service <https://github.com/lockss/laaws-crawler-service>`_ version 1.2.1

*  `LOCKSS Metadata Service <https://github.com/lockss/laaws-metadataservice>`_ version 2.8.1

*  `LOCKSS SOAP Compatibility Service <https://github.com/lockss/laaws-soap-service>`_ version 1.6.1

*  `PostgreSQL <https://www.postgresql.org/>`_ version 14.7 (14.7-alpine container)

*  `Pywb <https://github.com/webrecorder/pywb>`_ version 2.8.3 (custom 2.8.3-1 container)

*  `OpenWayback <https://github.com/iipc/openwayback>`_ version 2.4.1 (unreleased post-2.4.0 build, custom 2.4.1-2 container)

-------------------
LOCKSS 2.0.92-beta2
-------------------

:Released: 2026-11-18

LOCKSS 2.0.92-beta2 is a security release of LOCKSS 2.0-beta2.

.. rubric:: Release Notes

*  **Security**.

   *  Add the ``-XX:-UseBASE64Intrinsics`` mitigation for :doc:`lockss-portal:security/cve-2026-114938` to Java 17 invocations.

.. rubric:: Component Versions

LOCKSS 2.0.92-beta2 consists of a configurable set of the following components:

*  `LOCKSS Installer <https://github.com/lockss/lockss-installer>`_ version 2.0.92-beta2

*  `LOCKSS Repository Service <https://github.com/lockss/laaws-repository-service>`_ version 2.16.0

*  `LOCKSS Configuration Service <https://github.com/lockss/laaws-configservice>`_ version 2.10.0

*  `LOCKSS Poller Service <https://github.com/lockss/laaws-poller>`_ version 2.8.0

*  `LOCKSS Crawler Service <https://github.com/lockss/laaws-crawler-service>`_ version 1.2.0

*  `LOCKSS Metadata Service <https://github.com/lockss/laaws-metadataservice>`_ version 2.8.0

*  `LOCKSS SOAP Compatibility Service <https://github.com/lockss/laaws-soap-service>`_ version 1.6.0

*  `PostgreSQL <https://www.postgresql.org/>`_ version 14.7 (14.7-alpine container)

*  `Pywb <https://github.com/webrecorder/pywb>`_ version 2.8.3 (custom 2.8.3-1 container)

*  `OpenWayback <https://github.com/iipc/openwayback>`_ version 2.4.1 (unreleased post-2.4.0 build, custom 2.4.1-2 container)

-------------------
LOCKSS 2.0.91-beta2
-------------------

:Released: 2026-07-13

LOCKSS 2.0.91-beta2 is the second beta release of the LOCKSS 2.0 system.

.. rubric:: Release Notes

*  **Major changes**

   *  The artifact index uses PostgreSQL instead of Solr starting with this release, for much better performance.

   *  Most UI, REST and other port numbers have changed in this release, to simplify firewall configuration. See :numref:`LOCKSS 2.0-beta2 Port Changes` (:ref:`LOCKSS 2.0-beta2 Port Changes`).

   *  A beta version of officially supported Python clients to interact with the LOCKSS 2.x REST APIs is now available for testing.

*  **LOCKSS 1.x to 2.x migration**

   *  For new-host migrations where crawling from a known IP is important (such as in the GLN), added infrastructure to proxy through the v1 instance during migration, and related logic in ``configure-lockss``.

   *  In new-host or same-host migrations where crawl rates from a given IP address are important, the v1 and v2 crawl rates each can be halved globally during the migration to avoid exceeding maximum crawl rates.

   *  Added a migration banner on most UI screens while migration from LOCKSS 1.x is in progress.

*  **Platform**

   *  Upgraded to :term:`K3s` 1.31.5+k3s1.

   *  Previously, some log files were not rotated; they are now rotated with Logrotate-centric containers, including in 3rd-party containers.

*  **Repository**

   *  Support adding a specified artifact version.

   *  Allow replacing a specified uncommitted artifact version.

   *  Now using one WARC journal per WARC file.

   *  Bring ``RestLockssRepository``'s ``callBulkOp`` in line with other client calls, and improve tests.

   *  Repository better detects "full disk" errors and reports them to clients, via a 500 or 507 response.

   *  Added repository error injection framework, to facilitate testing.

   *  Conditionally compress content depending on media type, only if not already compressed, for a configurable set of media types.

   *  Automatically detect situations requiring rebuilding the artifact index.

   *  Support URLs (artifact names) longer than 1024 characters (via a long URL table).

   *  Consolidated the ``/aus/{auid}/artifacts`` endpoint into ``/artifacts``; moved AUID to a query parameter

   *  Revamped paged iterator logic to not hold database connections open.

   *  ``ArtifactIndex`` and ``WarcArtifactDataStore`` versioning and upgrade support.

   *  Ensure multiple storage areas are filled evenly.

   *  By default, potentially huge temp files used during artifact upload are stored in the first :term:`content storage area` instead of the :term:`temporary storage area`.

*  **Metadata**

   *  The LOCKSS Metadata Extraction Service has been merged into the :ref:`LOCKSS Metadata Service`.

   *  Rework metadata job queueing and database upgrading to fix bugs and accommodate concurrent access by v1 during migration.

*  **Core**

   *  Make the size of the REST client connection pool configurable.

   *  Allow REST client read/connect timeouts to be changed without restart; default read timeout changed to 1 hour.

   *  Apply missing non-default AU config params from TDB at AU config time.

   *  Added ``plugin_allow_start_url_error`` plugin key.

   *  Added ``isKubernetes()`` and ``isRuncluster()`` methods to platform version; disallow blanks in platform version name and handle semantic versions.

   *  Many updated dependencies.

   *  Enabled ``AccountManager`` by default.

   *  Added ``QueryUrlNormalizer``.

   *  Allow permission page redirects to take off-host excursion and return to original host/URL.

   *  Handle ``Content-Encoding: ""`` header as null.

   *  Made ports in the Content Server Options servlet read only (as they are in fact not yet configurable through the UI in LOCKSS 2.x).

   *  Removed ``ConfigParamDescr.InvalidFormatException`` in favor of ``AuParamType.InvalidFormatException``.

   *  Fixed temp file leaks.

*  **API changes**

   *  Make result pagination more consistent across services and collections.

   *  Improve REST error handling and error responses.

   *  Changed configuration service REST endpoint paths: ``normalizeUrl`` to ``normalizeurl``, ``mimeType`` to ``mediatypes``.

   *  Clean up and update API specifications for ``PageInfo``, ``ArtifactPageInfo``, ``AuidPageInfo``, ``AuSize``, ``RepositoryInfo`` (nullable properties, renamed ``resultsPerPage`` to ``itemsInPage``).

   *  Propagated enum changes (``IncludeContentEnum``, ``BulkAuOpEnum``, etc.) from crawler and poller services.

*  **Security**

   *  IP access control lists for admin access and content access are enforced for third-party services (:ref:`PostgreSQL`, :ref:`Pywb`, :ref:`OpenWayback`).

   *  Temporarily relax strict access control to Account Manager endpoints, in order to allow the migrator to migrate user accounts.

   *  Add role-based authorization uniformly to all REST services.

*  **Performance**

   *  Pipelined artifact iterator, primarily to improve hash performance.

   *  Increased buffer size when reading large WARCs.

*  **Web replay**

   *  Pywb and OpenWayback work better thanks to several fixes.

   *  OpenWayback now supplies credentials to the repository.

   *  AU detail page in the UI now links to Pywb and OpenWayback (if they're configured).

   *  Find the first start URL with content for the default replay URL.

   *  Added `requested_disposition` query parameter (ported from lockss-daemon).

   *  Port `ServeContent` rewrite-for-stem-map logic from lockss-daemon.

   *  Added CDX record endpoint improvements.

   * Don't rewrite ``data:`` URLs.

*  **Bug fixes**

   *  Endpoints allowing un-credentialed access now grant correct privileges to credentialed clients.

   *  Ensure proper URL-encoding of query and path args in REST request URLs.

   *  In plugins with alternative permission URLs, a permission fetch failure could mask failure to fetch a required start URL, erroneously allowing a crawl to appear successful even though it had failed.

   *  Ensure all services are notified of relevant config changes via a ``ConfigChanged`` notification.

   * Prevented `ServeContent` and `ViewContent` from sending incorrect (compressed) content length.

   *  Check global excludes when following redirects.

   *  Fixed a metadata indexing enabling/disabling bug.

*  **TDB tools**

   *  Add ``titleName`` trait to supplant the title block's name.

   *  Make title sets based on publisher names, not publisher blocks.

   *  Add AU-level DOI and demote title-level DOI.

   *  ``TdbXml`` set of publisher names now reset between multiple segments (e.g. ``--output-dir``).

.. rubric:: Component Versions

LOCKSS 2.0.91-beta2 consists of a configurable set of the following components:

*  `LOCKSS Installer <https://github.com/lockss/lockss-installer>`_ version 2.0.91-beta2

*  `LOCKSS Repository Service <https://github.com/lockss/laaws-repository-service>`_ version 2.16.0

*  `LOCKSS Configuration Service <https://github.com/lockss/laaws-configservice>`_ version 2.10.0

*  `LOCKSS Poller Service <https://github.com/lockss/laaws-poller>`_ version 2.8.0

*  `LOCKSS Crawler Service <https://github.com/lockss/laaws-crawler-service>`_ version 1.2.0

*  `LOCKSS Metadata Service <https://github.com/lockss/laaws-metadataservice>`_ version 2.8.0

*  `LOCKSS SOAP Compatibility Service <https://github.com/lockss/laaws-soap-service>`_ version 1.6.0

*  `PostgreSQL <https://www.postgresql.org/>`_ version 14.7 (14.7-alpine container)

*  `Pywb <https://github.com/webrecorder/pywb>`_ version 2.8.3 (custom 2.8.3-1 container)

*  `OpenWayback <https://github.com/iipc/openwayback>`_ version 2.4.1 (unreleased post-2.4.0 build, custom 2.4.1-2 container)
