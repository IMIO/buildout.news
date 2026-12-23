1.7.6 (unreleased)
------------------

- Nothing changed yet.


1.7.5 (2026-12-23)
------------------

- pas.plugins.kimug 2.0.1, from the buildout.smartweb pins

    - Support Plone 6.2 / Python >=3.11 only
      [remdub]

    - WEB-4556 : Fix the settings check of the control panel, which reported an
      error when the Keycloak client has a relative redirect URI
      (``/acl_users/oidc/callback``): resolve it against the root URL of the client,
      as Keycloak does. Name the plugin in the logged error.
      [remdub]

    - WEB-4557 : Import the members of every group listed in ``allowed_groups`` with
      ``@@keycloak_users``. Only the first group found in Keycloak was imported.
      [remdub]

- WEB-4554 : plone.observability 2.1.0, from the buildout.smartweb pins, no longer checked
  out from a fork: a ``gc.pause`` span fills the gap a long garbage collection leaves in a
  trace, and Plone pages get their ``viewletmanager`` and ``viewlet`` spans
  [remdub]


1.7.4-quick (2026-12-15)
------------------------

- Plone 6.2.4: security fixes of Plone Security Hotfix 20261215 (CMFPlone, CMFEditions,
  CMFDiffTool, plone.app.standardtiles, plone.tiles, plone.app.portlets, plone.app.event,
  plone.protect, AccessControl). Docker image on plone-base 6.2.4 and zc.buildout 6.1.0
  [thomlamb]

- plone.observability 2.0.1, from the buildout.smartweb pins: request metrics count
  logged-in requests as ``auth="authenticated"`` (they all counted as ``anonymous``)
  [remdub]


1.7.3 (2026-12-09)
------------------

- Drop the plone.observability fork checkout: 2.0.0 is released
  [remdub]


1.7.2 (2026-12-07)
------------------

- imio.news.core 2.1.1

    - WEB-4539 : ODWB (security) : ``@odwb`` and ``@odwb_entities`` now require
      ``cmf.ManagePortal`` (was ``zope2.View``): an anonymous GET no longer pushes
      the whole site to ODWB.
      [boulch]


1.7.1 (2026-12-03)
------------------

- Trace less: check out plone.observability from a fork (as buildout.smartweb) until a
  release names the root request span after the HTTP method alone
  [remdub]


1.7.0 (2026-12-01)
------------------

- imio.news.core 2.1.0

    - WEB-4543 : Add an optional ``smartweb_site_url`` field on entities: the URL of the public
      SmartWeb site of the entity (http or https). Only a Manager changes it (``cmf.ManagePortal``);
      everyone reads it, the REST API included, so that mcp-omnia links its answers to that website.
      [boulch]

- WEB-4533 : Plone 6.2.3 migration. Extend the Plone 6.2.3 pins and the pins and
  sources of buildout.smartweb.
  [boulch]

- Add plone.observability, as in buildout.smartweb: health probes on port
  8081 (``/live``, ``/ready``, ``/startup``), ``@@metrics`` endpoint and
  OpenTelemetry tracing (inactive until ``OTEL_EXPORTER_OTLP_ENDPOINT`` is set).
  [boulch]

- WEB-4533 : Add ``make test``: build the production image, boot it with Postgres and
  memcached, and run smoke tests (``IMIO/gha`` ``plone-image-test-notify`` checks plus
  ``tests/test_news.py``). CI runs them on pull requests, and ``staging.yml`` on each
  push to ``main``: it tags the image ``:staging`` and deploys it only if they pass, so a
  failing image is never deployed nor promoted to production. Add the Plone 6.2
  migration guide (``docs/plone62-migration.md``)
  [remdub]

- WEB-4533 : Bump packages for PEP 420 native namespaces and drop of ``pkg_resources``.
  More details for each package in the changelog of its own repository (linked below).

    - `collective.autopublishing 2.0.0 <https://github.com/collective/collective.autopublishing/blob/master/CHANGES.md>`__
    - `collective.behavior.talcondition 2.0.0 <https://github.com/collective/collective.behavior.talcondition/blob/master/CHANGES.md>`__
    - `collective.fingerpointing 2.0.0 <https://github.com/collective/collective.fingerpointing/blob/master/CHANGES.rst>`__
    - `collective.messagesviewlet 2.0.0 <https://github.com/collective/collective.messagesviewlet/blob/master/CHANGES.rst>`__
    - `collective.privacy 2.0.0 <https://github.com/collective/collective.privacy/blob/master/CHANGES.rst>`__
    - `collective.timedevents 2.0.0 <https://github.com/collective/collective.timedevents/blob/master/CHANGES.rst>`__
    - `collective.upgrade 3.0.0 <https://github.com/collective/collective.upgrade/blob/master/CHANGES.rst>`__
    - `imio.gdpr 2.0.0 <https://github.com/IMIO/imio.gdpr/blob/master/CHANGES.rst>`__
    - `imio.news.core 2.0.0 <https://github.com/IMIO/imio.news.core/blob/main/CHANGES.rst>`__
    - `imio.news.policy 2.0.0 <https://github.com/IMIO/imio.news.policy/blob/main/CHANGES.rst>`__
    - `imio.omnia.core 2.0 <https://github.com/IMIO/imio.omnia.core/blob/master/CHANGES.rst>`__
    - `imio.omnia.tinymce 2.0 <https://github.com/IMIO/imio.omnia.tinymce/blob/master/CHANGES.rst>`__
    - `imio.pyutils 1.3.0 <https://github.com/IMIO/imio.pyutils/blob/master/CHANGES.rst>`__
    - `imio.smartweb.common 2.0.0 <https://github.com/IMIO/imio.smartweb.common/blob/main/CHANGES.rst>`__
    - `imio.smartweb.locales 2.0.0 <https://github.com/IMIO/imio.smartweb.locales/blob/main/CHANGES.rst>`__

  The other packages come with the pins of buildout.smartweb: see its
  `changelog <https://github.com/IMIO/buildout.smartweb/blob/main/CHANGES.rst>`__.
  [boulch, remdub]


1.6.26 (2026-11-12)
-------------------

- WEB-4531 : Plone security fix 20261110
  [remdub, boulch]

- imio.smartweb.common 1.2.65

    - Add ``@vocabulary-translations/<vocabulary_name>`` endpoint.
      It gives the token and the title in fr, nl, de and en of each term of a vocabulary.
      [boulch]

    - WEB-4530 : Load the "JavaScript integration (head)" snippet through
      ``@@get_analytics``, after cookie consent, like the footer one. It was
      rendered in the page head, so trackers pasted there ran before consent.
      [remdub]

- imio.smartweb.common 1.2.64

    - WEB-4507 : Fix the ``started_zope`` startup subscriber: commit the resource
      registry mtime update, which was never saved, so the ``resourceRegistries``
      ETag changes at each instance restart. Close the ZODB connection it opened,
      which stayed idle in transaction on PostgreSQL for the whole process lifetime.
      [remdub]

- imio.news.core 1.2.30

    - WEB-4520 : Fix HTTP 500 when you click "Categorize with AI" on a new news item.
      [boulch]


1.6.25 (2026-10-27)
-------------------

- imio.smartweb.locales 1.1.34 => 1.1.51

    - Add some translations for smartweb instances
      [boulch]

    - Update translations
      [boulch]

- imio.news.core 1.2.29

    - Search endpoints (``@search``, ``@search_entity``, ``@search_newsfolder_for_entity``,
      ``@search_newsitems``) : the ``Last-Modified`` header and the ETag now use the time of
      the last change in the news of the entity (``entity_uid`` or ``UID`` parameter).
      Before, they used the modification date of the site. Varnish then always got a 304
      and kept the old results. When the entity is not known, no 304 is sent.
      [boulch]

    - Search endpoints : a change on a news item now also clears the cache of the entities
      whose news folders show this news item (``populating_newsfolders``), also after a move.
      [boulch]

    - Search endpoints : after the commit of a change in the news, send a BAN of the search
      endpoints to the Varnish servers (``CACHING_SERVERS``). The clients get the new results
      at once, not after the end of the Varnish TTL. Send the BAN only one time for each
      transaction, and not when the transaction fails.
      Requires imio.smartweb.common >= 1.2.62 (``ban_physicalpath`` sends the BAN after the
      commit).
      [boulch]

    - Migrate dev environment to Plone 6.1.5 & buildout 5
      [remdub]
    - WEB-4467 : Update the delete action permission check to allow owners to delete their own
      NewsFolder without requiring ``Delete objects`` on the parent Entity.
      [boulch]

    - WEB-4467: Run the faceted navigation configuration with temporary Manager privileges,
      allowing local Contributors to add NewsFolders without granting Editor or
      Reviewer permissions on the Entity workflow.
      [boulch]

- imio.smartweb.common 1.2.56 => 1.2.63

    - WEB-4404 : Add a ``lastBan`` ETag component, the time of the site's last
      BAN. A BAN (message, footer, hero banner) now changes the pages ETag, so
      browsers get the new page instead of a 304.
      [remdub]


1.6.24 (2026-07-07)
-------------------

- imio.news.policy 1.1.11

    - Update to Plone 6.1.5 and buidlout 5-x versions.
      [boulch]

    - OIA-106 : Install and use imio.omnia.tinymce
      [boulch]

- imio.smartweb.common 1.2.56

    - update to Plone 6.1.5 and buidlout 5-x versions
      [bouch]

    - OIA-106: Remove the legacy IA TinyMCE plugins SELECTIVELY in the 1039->1040
      upgrade (Python handler) instead of purging the whole ``plone.custom_plugins``
      list, so plugins appended by other add-ons (e.g. ``omnia`` from
      imio.omnia.tinymce) are preserved regardless of upgrade ordering.
      [boulch]

    - OIA-106 : Remove the IA tools from TinyMCE (custom plugins, IA menu and toolbar button),
      unregister the ``tinymce.js`` resource and drop the now-unused JS files.
      Upgrade step 1039 -> 1040.
      [boulch]

    - OIA-106 : Get the IA service URL and authentication from ``imio.omnia.core``
      (``IOmniaCoreAPIService`` adapter) instead of the local ``IPA_URL`` /
      ``APPLICATION_ID`` / ``PROJECT_ID`` constants, which are removed from
      ``config.py``. Impacts the suggested titles / categorization views and the
      categorization widget.
      [boulch]

    - OIA-106 : Pre-fill the ``imio.omnia.core`` control panel fields
      ``application_id`` and ``organization_id`` from the legacy ``application_id``
      and ``PROJECT_ID`` env vars (on install and via upgrade step 1040 -> 1041),
      unless already set.
      [boulch]

    - OIA-106 : Set the ``imio.omnia.core`` control panel default settings
      (``core_api_url`` and ``enable_proxy``) on install and via upgrade step
      1041 -> 1042. Configuration moved from ``imio.smartweb.policy``.
      [boulch]

- imio.smartweb.common 1.2.55

    - Resolve the directory base URL for the remote entities vocabulary from the
      ``imio.smartweb.common.directory_url`` registry record (falls back to the
      ``DIRECTORY_URL`` env var / default).
      [boulch]

    - Reduce ``@search`` ``b_size`` to 3000.
      [boulch]

- Update to Plone 6.1.5 and buidlout 5-x versions.
  [boulch]


1.6.23-quick (2026-06-23)
-------------------------

- Security fixes in plone.app.contenttypes, plone.app.dexterity, plone.app.event,
  plone.app.portlets, RestrictedPython, plone.app.textfield, plone.restapi
  [remdub]


1.6.22 (2026-06-23)
-------------------

- imio.smartweb.common 1.2.55

    - Resolve the directory base URL for the remote entities vocabulary from the
      ``imio.smartweb.common.directory_url`` registry record (falls back to the
      ``DIRECTORY_URL`` env var / default).
      [boulch]

    - Reduce ``@search`` ``b_size`` to 3000.
      [boulch]

- pas.plugins.kimug 1.8.0

  - WEB-4448: Add Kimug Authenticated Users role and grant it to plugin-created users
    (new users on creation, existing users via the 1006→1007 upgrade step).
    [boulch, remdub]

- imio.news.policy 1.1.10

    - Migrate to Plone 6.1.4
      [remdub]

- imio.news.policy 1.1.9

    - KEYC-77: Remove pas.plugins.imio from dependencies
      [remdub]

    - Migrate to Plone 6.1.3
      [boulch]


1.6.21-quick (2026-06-18)
-------------------------

- pas.plugins.kimug 1.7.2

    - Add reviewer roles to sso-apps users
      [remdub]


1.6.20-quick (2026-06-18)
-------------------------

- pas.plugins.kimug 1.7.1

    - Send an explicit `User-Agent` header when fetching Keycloak's JWKS: PyJWT's
      `PyJWKClient` defaults to `Python-urllib/<ver>`, which the production Keycloak
      WAF rejects with `403 Forbidden`, breaking Bearer-token verification. Each
      JWKS client is now built with `User-Agent: pas.plugins.kimug`.
      [bsuttor]


1.6.19 (2026-06-17)
-------------------

- pas.plugins.kimug 1.4.0 => 1.7.0

    - KEYC-77 : SSO-apps migration
      [remdub, bsuttor]

- imio.smartweb.common 1.2.54

    - CITIBDC-585: Register topics as a Collection criterion
      [boulch]

- imio.smartweb.common 1.2.53

    - WEB-4423 : Use RateLimiter in geocode_object to respect Nominatim's 1 req/s policy and catch GeocoderRateLimited so bulk imports are not aborted on 429.
      [remdub]

- imio.smartweb.common 1.2.52

    - Add timeouts for requests
      [boulch]

    - Add _has_children_of_type filter to search_from_json
      [boulch]

    - Use WEBSITE_HOSTNAME env var as Host header for BAN requests, falling back to portal.absolute_url() netloc. Adapt tests accordingly.
      [remdub]

- imio.smartweb.common 1.2.51

    - WEB-4404 : Fix ban_physicalpath: fall back to HTTP_HOST when X-Forwarded-Host is absent (direct Varnish → Plone topology). Add tests for caching.py.
      [remdub]

- imio.smartweb.common 1.2.50

    - WEB-4367 : Add avif to allowed image types
      [thomlamb]


1.6.18-quick (2026-04-15)
-------------------------

- imio.news.core 1.2.28

    - Refactor ODWB remove() method to reuse get_news() — supports all contexts like reply()
      [boulch]


1.6.17 (2026-04-14)
-------------------

- DEVOPS-314 : Dummy release, verifying recent CI/CD pipeline updates. No application changes.
  [remdub]


1.6.16-quick (2026-04-14)
-------------------------

- imio.news.core 1.2.27

    - Refactor ODWB endpoint to use generator-based batching and add Entity context support
      [boulch]


1.6.15 (2026-04-13)
-------------------

- imio.news.core 1.2.26

    - Fix image URL for ODWB using DOMAINS env variable and add upgrade step to resend all published news to ODWB
      [boulch]

- imio.news.core 1.2.25

    - WEB-4406: Attempt to fix missing lead images in ODWB preview (preview.html is an unwanted entry, hard to reproduce in staging)
      [boulch]


1.6.14 (2026-03-30)
-------------------

- imio.smartweb.common 1.2.49

    - OIA-109 : OMNIA : Add custom logo for TinyMCE IA Accessible button
      [thomlamb]

- imio.smartweb.common 1.2.48

    - WEB-3859 : "Instance-level cached" statics vocabularies
      [boulch]

    - Migrate to Plone 6.1.4
      [boulch]

    - OIA-109 : OMNIA : Improve handling of "Not enough content to categorize" message for imio.directory.Contact
      [boulch]

- WEB-4366 : Increase target number of objects in memory per cache
  [boulch]

- imio.news.core 1.2.24
    
    - OIA-109 : OMNIA : Add ia "CategorizeContent" and titles proposal generation features on imio.news.NewsItem
      [boulch]


1.6.13 (2026-03-16)
-------------------

- imio.news.core 1.2.23
    - OIA-109 : IPA : Add ia "CategorizeContent" and titles proposal generation features on imio.events.Event
      [boulch]

    - WEB-4366 : Refactor @search caching endpoint to use entity_uid instead of newsfolder_uid to avoid some side effects and cache misses when news folders are added/removed/changed for an entity
      [boulch]

- imio.smartweb.common 1.2.47

    - OIA-109 : OMNIA : Add some fields to check to be able to "CategorizeContent" with imio.directory.Contact
      [boulch]

- imio.smartweb.common 1.2.46

    - WEB-4373 : Send JWT Bearer token in all Omnia/IPA API requests
      [remdub]

    - OIA-118 : Consuming the make_accessible endpoint in TinyMCE
      [boulch]

    - WEB-4366 : Add entity_uid to ignored params for search-filters endpoint to avoid catalog warning
      [boulch]

    - CITIBDC-507 : Don't send data to ODWB when in preprod environment
      [remdub]


1.6.12 (2026-02-24)
-------------------

- imio.news.core 1.2.22

    - UNDO RAM caching to @search endpoint - too many side effects
      [boulch]


1.6.11 (2026-02-23)
-------------------

- imio.news.core 1.2.21

    - WEB-4366 : Add entity_uid in request to return good entity data
      when we get data from cache with missing/removed selected_news_folders
      [boulch]


1.6.10 (2026-02-10)
-------------------

- imio.news.core 1.2.20

    - WEB-4366 : Fix : Ensure we've got UID in good format
      [boulch]


1.6.9 (2026-02-09)
------------------

- imio.news.core 1.2.19

    - WEB-4366 : Enhance @search caching endpoint.
      [boulch]

- imio.smartweb.common 1.2.45

    - Implement a function to get a parent from object acquisition with a specific interface
      [boulch]

    - Change OMNIA default staging url
      [boulch]

- imio.smartweb.common 1.2.44

    - Change french text to (default) english
      [boulch]

- imio.smartweb.common 1.2.43

    - OIA-109 : Refactor "CategorizeContent" feature from imio.smartweb.core to imio.smartweb.common
      [boulch]

    - OIA-109 : Refactor "suggested titles" feature from imio.smartweb.core to imio.smartweb.common
      Use it as a behavior <element value="imio.smartweb.ia.titles"/> (instead of plone.basic)
      [boulch]


1.6.8 (2026-02-08)
------------------

- imio.news.core 1.2.18

    - WEB-4366 : Add RAM caching to @search endpoint. Try to reduce latency
      [boulch]

    - Migrate to Plone 6.1.3
      [boulch]


1.6.7 (2025-12-11)
------------------

- imio.smartweb.common 1.2.42

    - Add a new type of request in @find endpoint
      [boulch]


1.6.6 (2025-11-30)
------------------

- imio.smartweb.locales 1.1.30 => 1.1.34

    - Update/Add translations
      [boulch]

- imio.smartweb.common 1.2.41

    - IAK-77 : IPA : Change icon with omnia set
      [thomlamb]

    - IAK-77 : IPA : Add new header to queries + some Refactoring
      [boulch]
    - IAK-77 : IPA : Add IA buttons to TinyMCE + fix payload
      [boulch]

- imio.smartweb.common 1.2.40

    - Catch Exception on geocoding to avoid blocking content creation
      if geopy service is down
      [remdub]


1.6.5 (2025-11-05)
------------------

- pas.plugins.kimug 1.4.0

    - Upgrade dev environment to Plone 6.1.3
      [remdub]

    - WEB-4322 : Override views related to user management
      We no longer create or modify users in Plone
      This is now handled by Keycloak
      [remdub]

    - Remove deprecated methods related to redirect uris
      We are not using those methods anymore since 1.3.0
      [remdub]


1.6.4 (2025-11-03)
------------------

- imio.smartweb.common 1.2.39

    - Migration to Plone 6.1.3
      [boulch]

- Migrate to Plone 6.1.3
  [boulch]


1.6.3 (2025-10-06)
------------------

- imio.news.core 1.2.17

    - WEB-4307: Fix zcml override for fc-delete action (trash icon in folder_contents)
      [boulch]

    - SUP-46633 : Refactored deletion checks: ignore news items when counting apply restriction only to news folders or folders containing items.
      [boulch]

- imio.smartweb.common 1.2.37

    - Add new @find endpoint to find content in instance
      [boulch]

- imio.smartweb.common 1.2.36

    - WEB-4278 : Create translated (de) iam vocabulary for e-guichet (citizen project)
      [boulch]

    - WEB-4278 : Create translated (de) topics vocabulary for e-guichet (citizen project)
      [boulch]

    - WEB-4269 : Add Horizontal Rule option to the insert menu in TinyMCE
      [remdub]


1.6.2 (2025-09-30)
------------------

- pas.plugins.kimug 1.3.1

    - Do not gave administrator role for users in group iA.Smartweb.
      [bsuttor]

- pas.plugins.kimug 1.3.0

    - Skip OIDC settings configuration when Plone site or OIDC plugin is unavailable
      [remdub]

    - Set "came_from" session variable from HTTP_REFERER instead of came_from request.
      [bsuttor]

    - In controlpanel status, check if the redirect_uris set in Keycloak match the ones set in the OIDC plugin.
      [remdub]

    - Set OIDC settings from environment variables on instance boot
      [remdub, bsuttor]

- pas.plugins.kimug 1.2.0

    - Add controlpanel
      [remdub]

    - Add a view to set OIDC settings
      [remdub]

    - Add a view to import Keycloak users to Plone.
      [bsuttor]


1.6.1 (2025-09-09)
------------------

- pas.plugins.kimug 1.1.5

    - Upgrade-step to clean authentic users
      [remdub]

- pas.plugins.imio 3.0.0

    - Rename views to legacy
      So we avoid calling them by mistake.
      [remdub]

    - Remove usergroups_useroverview override
      [remdub]


1.6.0 (2025-08-29)
------------------

- imio.news.policy 1.1.8

    - KEYC-23 : Add upgrade step to install kimug
      [bsuttor]


1.5.2 (2025-06-25)
------------------

- imio.smartweb.common 1.2.36

    - WEB-4278 : Create translated (de) iam vocabulary for e-guichet (citizen project)
      [boulch]

    - WEB-4278 : Create translated (de) topics vocabulary for e-guichet (citizen project)
      [boulch]

    - WEB-4269 : Add Horizontal Rule option to the insert menu in TinyMCE
      [remdub]

- imio.news.core 1.2.16

    - WEB-4279 : Fix a bug when subscripting news folder to another Sometimes, removed/missing local categories failed when reindexing objects
      [boulch]

    - WEB-4278 : Create translated (de) news categories vocabulary for e-guichet (citizen project)
      [boulch]


1.5.1 (2025-05-26)
------------------

- imio.smartweb.common 1.2.35

    - CITI-7 : Fix retrieving mimeType for some picture files
      [boulch]

- imio.smartweb.common 1.2.34

    - WEB-4258 : Temporary CSS fix to unhide the "External link" tab when adding a new link.
      This a temporary fix while waiting for a new release in imio_smartweb_themes
      [remdub]

- imio.smartweb.common 1.2.33

    - WEB-4259 : Override plone.volto summary_serializer_metadata to solve a problem with new
      metadata fields being added to the summary serializer and breaking our search endpoints
      [bsuttor, remdub]

- imio.smartweb.common 1.2.32

    - WEB-4250 : Quick fix : Since Plone 6.1, AjaxSelectWidget is displaying in edit mode even if mode is "display"
      [boulch]

- imio.smartweb.locales 1.1.30

    - WEB-4260 : Override default Plone translation for TinyMCE "Insert link"
      We don't allow to upload files through the TinyMCE editor, so we don't need this
      [remdub]


1.5 (2025-05-20)
----------------

- imio.smartweb.locales 1.1.29

    - Update dev environment to Plone 6.1-latest
      [remdub]

- imio.news.core 1.2.15

    - Update Python classifiers to be compatible with Python 3.13
      [remdub]

    - Upgrade dev environment to Plone 6.1-latest
      [remdub]

    - Update Python classifiers to be compatible with Python 3.12
      [remdub]

    - Migrate to Plone 6.0.14
      [boulch]

    - WEB-4119 : Prevent removing news folder if there is at least 1 news in it
      [boulch]

- imio.news.policy 1.1.7

    - Upgrade dev environment to Plone 6.1-latest
      [remdub]

    - Update Python classifiers to be compatible with Python 3.13
      [remdub]

    - Update Python classifiers to be compatible with Python 3.12
      [remdub]

    - Migrate to Plone 6.0.14
      [boulch]

- imio.smartweb.common 1.2.31

    - Dirty css fix to hide the "Upload" button in the new pat-contentbrowser
      [remdub]

- imio.smartweb.common 1.2.30

    - Upgrade missing TinyMCE settings to version 7
      [remdub]

- imio.smartweb.common 1.2.29

    - Upgrade TinyMCE settings to version 7
      [remdub]

- imio.smartweb.common 1.2.28

    - Upgrade dev environment to Plone 6.1-latest
      [remdub]

    - Add tests for Plone 6.1-latest and add Python 3.13
      [remdub]

- collective.upgrade (plone61 branch)

    - Portal_properties is no longer a persistent tool (Plone 6.1 compatibility)
      [bsuttor]

- zope.session 5.1

    - Python 3.10, 3.11 compatibility
      For more details, see : https://raw.githubusercontent.com/zopefoundation/zope.session/refs/heads/master/CHANGES.rst

- z3c.unconfigure 2.1

    - Python 3.12, 3.13 compatibility
      For more details, see : https://raw.githubusercontent.com/zopefoundation/z3c.unconfigure/refs/heads/master/CHANGES.rst

- z3c.jbot 2.2

    - Drop support for Python 3.8
      For more details, see : https://raw.githubusercontent.com/zopefoundation/z3c.jbot/refs/heads/master/CHANGES.rst

- RelStorage 4.1.1

    - Python 3.13 compatibility
      For more details, see : https://raw.githubusercontent.com/zodb/relstorage/refs/heads/master/CHANGES.rst

- psycopg2 2.9.10

    - Python 3.13 compatibility
      For more details, see : https://raw.githubusercontent.com/psycopg/psycopg2/refs/heads/master/NEWS

- plone.gallery 1.1.6

    - For more details, see : https://raw.githubusercontent.com/plone/plone.gallery/refs/heads/master/CHANGES.rst

- pas.plugins.authomatic 2.0.0rc3

    - Pinned new version for Plone 6.1 compatibility
      For more details, see : https://raw.githubusercontent.com/collective/pas.plugins.authomatic/refs/heads/main/CHANGELOG.md

- pas.plugins.imio 2.1

    - Plone 6.1 compatibility.
      [remdub]


1.4.8 (2025-03-19)
------------------

- imio.smartweb.common 1.2.27

    - WEB-4122 : Create adapter/validator to filter valid image mimetype in our solutions
      [boulch]

- imio.smartweb.common 1.2.26

    - WEB-4212: Fixe i18n:domain for skip to content
      [thomlamb]

- imio.smartweb.common 1.2.25

    - WEB-4232 : Fix JQuery.
      Version 1.2.24 contained issues affecting the smooth running of the preventing deletion of a taxonomy term
      [boulch]

- imio.smartweb.common 1.2.24

    - WEB-4232 : Refactoring of the code that prevents the deletion of a taxonomy term if it is used in at least one object
      [boulch]

- imio.smartweb.common 1.2.23

    - WEB-3718 : Accessibility : Add aria-label for consent buttons
      [boulch]

- WEB-4226 : Use waitress instead of gunicorn
  The issue leading to a high load with waitress has been fixed in waitress 3.0.1
  See https://github.com/Pylons/waitress/pull/435
  [remdub]


1.4.7 (2025-02-24)
------------------

- imio.smartweb.common 1.2.22

    - WEB-4153 : Ruleset plone.stableResource for image scales
      [remdub]


1.4.6 (2025-02-02)
------------------

- Set event log level to error in production configuration and debug in dev configuration
  [bsuttor]

- imio.smartweb.common 1.2.21

    - Fix: Updated to align scale behavior with the fix in plone.scale ([commit a352815](https://github.com/plone/plone.scale/commit/a352815#diff-24f46fc714c6d36041bcea7e64a7d5aeceacd929eb802655276a1d8f4b4576f4R209))
      [boulch]


1.4.5 (2025-01-29)
------------------

- Migrate to Python 3.12, Plone 6.0.14
  [boulch, remdub]

- z3c.jbot 2.1

    - Fix error when Plone site is not yet set as in first index_html call on Zope
      [bsuttor]


1.4.4 (2025-01-20)
------------------

- imio.news.policy 1.1.6

    - WEB-4153: Increase caching values
      [remdub]


1.4.3 (2025-01-09)
------------------

- imio.news.core 1.2.14

    - WEB-4153 : Add a new cacheRuleset to use with our custom rest endpoints
      [remdub]

- imio.news.policy 1.1.5

    - WEB-4153: Set moderateCaching for imio.news.core.rest
      [remdub]


1.4.2 (2024-10-14)
------------------

- Sync gunicorn version with Plone 6.0.9
  [remdub]


1.4.1 (2024-07-31)
------------------

- WEB-3995 : Bump RelStorage to 4.0.0
  [remdub]

- WEB-3995 : Bump psycopg2 to 2.9.9
  [remdub]

- Upgrade to Zope 5.9
  [remdub]


1.4 (2024-07-02)
----------------

- Upgrade docker image to Ubuntu 22.04
  [remdub]


1.3.10-quick (2024-06-21)
-------------------------

- imio.news.core 1.2.13

    - WEB-4088 : Use one state workflow for imio.news.NewsFolder / imio.news.Folder
      [boulch]

- imio.news.core 1.2.12

    - Add news lead image (preview scale) for odwb
      [boulch]


1.3.9 (2024-06-10)
------------------

- imio.news.core 1.2.11

    - WEB-4113 : Use `TranslatedAjaxSelectWidget` to fix select2 values translation
      [laulaz]

- imio.smartweb.common 1.2.17

    - WEB-4113 : Add `TranslatedAjaxSelectFieldWidget` to fix translations of initial
      values in select2 fields
      [laulaz]

- imio.smartweb.common 1.2.16

    - WEB-4107 : Update resource registries modification time (used as ETag) at Zope startup
      [laulaz]


1.3.8-quick (2024-05-31)
------------------------

- imio.news.core 1.2.10

    - WEB-4088 : Fix missing include in zcml for ODWB endpoints
      [laulaz]


1.3.7 (2024-05-30)
------------------

- imio.smartweb.common 1.2.15

    - Fix missing ZCML dependency
      [laulaz]

- imio.news.core 1.2.9

    - WEB-4101 : Add index for local category search
      [laulaz]

    - Fix bad permission name
      [laulaz]

    - WEB-4088 : Cover use case for sending data in odwb for a staging environment
      [boulch]

    - WEB-4088 : Add some odwb endpoints (for news , for entities)
      [boulch]

- imio.smartweb.locales 1.1.18

    - Add missing FR translations
      [laulaz]

- imio.smartweb.locales 1.1.17

    - Add missing fr/de/nl translations for Skip to content/navigation/footer
      [boulch]

    - Update translations
      [boulch]

- imio.smartweb.locales 1.1.16

    - Add missing French translations for `Carre` & categories / topics display on items
      [laulaz]

    - Add missing fr, nl, de translations
      [boulch]

    - Update translations
      [boulch]

- imio.smartweb.locales 1.1.15

    - Add missing fr, nl, de translations
      [boulch]

- imio.smartweb.locales 1.1.14

    - Add missing fr, nl, de translations
      [boulch]

    - Update translations
      [boulch]

- imio.smartweb.common 1.2.14

    - Fix bundles: Remove obsolete patterns bundle and fix a previous upgrade for
      eea.facetednavigation
      [laulaz]

    - Fix translate call (was causing incorrect string in .po file)
      [laulaz]

    - Fix translation message string
      [laulaz]

- imio.smartweb.common 1.2.13

    - WEB-4088 : Cover use case for sending data in odwb for a staging environment
      [boulch]

    - Ensure translation of vocabularies when used with `AjaxSelectFieldWidget`
      [laulaz]

    - Remove useless `container_uid` from `search-filters` results
      [laulaz]

    - WEB-3864 : Ensure that a taxonomy term that is deleted is not used anywhere
      [boulch]

    - WEB-3862 : Unpatch (restore original) eea.facetednavigation jquery
      [laulaz]

- imio.smartweb.common 1.2.12

    - WEB-4102 : Add second skip to footer
      [thomlamb]

- Migrate buildout to Plone 6.0.9 (was already partly done)
  [laulaz]

- imio.smartweb.common 1.2.11

    - WEB-4101 : Fix vocabulary terms translation (for Topics only - for the moment)
      when used with `AjaxSelectFieldWidget`
      [laulaz]

- imio.smartweb.common 1.2.10

    - WEB-4101 : Change Topics field widget to keep value ordering
      [laulaz]

    - WEB-4088 : Implement some odwb utils and generic classes
      [boulch]

- imio.news.core 1.2.8

    - WEB-4101 : Use local category (if any) instead of category in `category_title` indexer
      [laulaz]


1.3.6 (2024-04-04)
------------------

- imio.news.core 1.2.7

    - Fix : serializer and message "At least one of these parameters must be supplied: path, UID"
      [boulch]

- imio.news.core 1.2.6

    - MWEBPM-9 : Add container_uid as metadata_field to retrieve news folder id/title in news serializer and set it in our json dataset
      [boulch]


1.3.5 (2024-03-25)
------------------

- imio.news.core 1.2.5

    - Fix template for translations
      [boulch]

- imio.smartweb.locales 1.1.13

    - Add missing fr, nl, de translations
      [boulch]

    - Update translations
      [boulch]

- imio.news.core 1.2.4

    - WEB-4068 : Add field to limit the new feature "adding news in any news folders" to some entities
      [boulch]

- imio.news.core 1.2.3

    - WEB-4068 : Adding news in any news folders where user have rights
      [boulch]


1.3.4 (2024-03-05)
------------------

- imio.news.core 1.2.2

    - WEB-4072, WEB-4073 : Enable solr.fields behavior on some content types
      [remdub]

    - WEB-4006 : Exclude some content types from search results
      [remdub]

    - MWEBRCHA-13 : Add versioning on imio.news.NewsItem
      [boulch]

- collective.solr 9.3.0

    - Add support of https connections
      [remdub]

    - Add french locales
      [remdub]

- collective.solr 9.2.3

    - Add upgrade step for missing stopwords registry entries
      [remdub]


1.3.3 (2024-02-12)
------------------

- imio.smartweb.common 1.2.9

    - WEB-4064 : Reindex SolR because of changes in schema
      [remdub]

- imio.smartweb.common 1.2.8

    - Fix skip content sr-only
      [thomlamb]

- imio.smartweb.common 1.2.7

    - WEB-4046 : Add css for "Skip to content"
      [thomlamb]

    - WEB-4046 : Add "Skip to content" link for a11y
      [laulaz]

    - WEB-4048 : Put focus on cookies accept button for a11y
      [laulaz]


1.3.2 (2024-01-29)
------------------

- imio.news.core 1.2.1

    - WEB-4041 : Handle new "carre" scale
      [boulch]

- imio.smartweb.common 1.2.6

    - WEB-4041 : Add new "carre" scale
      [boulch]

- imio.smartweb.common 1.2.5

    - WEB-4007 : Get ContactProperties out of imio.smartweb.core to also use it in imio.directory.core and simplifying formated schedule displaying in REACT directory view
      [boulch]

    - WEB-4029 : File and Image content types don't have WF so we set effective date equal to created date
      [boulch]

- imio.smartweb.common 1.2.4
    - WEB-3783 : Rebuild url with request.form datas (usefull with react views)
      [boulch]


1.3.1-quick (2023-11-23)
------------------------

- Release to force new docker tag / deploy after incomplete build
  [laulaz]


1.3 (2023-11-22)
----------------

- imio.smartweb.common 1.2.3

    - Improve image compression quality
      [laulaz]
  
    - Change portrait scales dimensions
      [laulaz]

- imio.smartweb.common 1.2.2

    - Fix missing values for facilities lists (causing None in REST views filters) See collective/collective.solr#366
      [laulaz]

    - Fix last upgrade steps: when run from command line, we need to adopt admin user to find private objects
      [laulaz]

    - WEB-4003 : Fix missing TextField mimetypes
      [laulaz]

- imio.smartweb.common 1.2.1

    - SUP-33128 : Fix eea.facetednavigation : Hide items with 0 results
      [boulch, laz]

    - Refactor less and js compilation + Add compilations files
      [boulch]

- imio.smartweb.locales 1.1.9

    - WEB-4018 : Add missing French translations (new termes in directory vocabulary)
      [boulch]
  
- imio.smartweb.locales 1.1.8

    - Add missing French translations
      [laulaz]

- imio.smartweb.locales 1.1.7

    - Add missing French translations
      [boulch]

    - Update translations
      [boulch]

- imio.smartweb.locales 1.1.6

    - Add missing French translations (external content section and contact section)
      [boulch]

- imio.smartweb.locales 1.1.5

    - Add missing translations
      [boulch]

- imio.smartweb.locales 1.1.4

    - Add missing French translation (folder_contents properties)
      [laulaz]

    - Migrate to Plone 6.0.4
      [boulch]

- Develop collective.solr to implement https connection DEVOPS-3
  [remdub]

- imio.news.core 1.2

    - WEB-3985 : Use new portrait / paysage scales & logic
      [boulch, laulaz]

    - WEB-3985 : Remove old cropping information when image changes
      [boulch, laulaz]

- imio.smartweb.common 1.2

    - WEB-3985 : New portrait / paysage scales & logic.
      We have re-defined the scales & sizes used in smartweb.
      We let the user crop only 2 big portrait / paysage scales and make the calculation behind the scenes for all
      other smaller scales.
      We also fixed the cropping information clearing on images changes.
      [boulch, laulaz]


1.2.5 (2023-10-09)
------------------

- imio.news.policy 1.1.4

    - WEB-3954 : Hide cropping action on Image type
      [boulch]
    - Migrate to Plone 6.0.4
      [boulch]

- imio.news.core 1.1.4

    - WEB-3989 : Fix infinite loop on object deletion
      [laulaz]

    - Migrate to Plone 6.0.4
      [boulch]

- Get pas.plugins.imio 2.0.9 from buildout.smartweb

    - Fix login could be id of user.
      [bsuttor]

    - Fix byte convertion error on python3.
      [bsuttor]

- imio.smartweb.common 1.1.8

    - WEB-3960 : Clean unhautorized xml chars out of text when added or modified contents Temporary patch.
      Waiting for this fix : plone/plone.app.z3cform#167
      [boulch]

    - WEB-3955 : Authentic sources : Crop view on Image type should not return scales
      [boulch]

- imio.smartweb.common 1.1.7

    - Change banner scale to have infinite height
      [laulaz]

    - Migrate to Plone 6.0.4
      [boulch]

- Rollback to Zope 5.8 for now because of a bug in POST requests with gunicorn
  [boulch]

- WEB-3781 : Add autopublish script
  [remdub]
  
- Migrate to Plone 6.0.4
  [boulch]


1.2.4 (2023-04-25)
------------------

- imio.smartweb.common 1.1.6

    - Don't use image_scales metadata anymore (Fix faceted)
      [boulch, laulaz]

    - Update object modification date if cropping was removed/updated
      [boulch, laulaz]

- imio.news.policy 1.1.3

    - Add module : collective.messagesviewlet
      [boulch]

    - Migrate to Plone 6.0.2
      [boulch]


1.2.3-quick (2023-03-20)
------------------------

- Push images to prod registry.
  [bsuttor]


1.2.2 (2023-03-19)
------------------

- imio.smartweb.common 1.1.5

    - WEB-3862 : Patch (Remove select2) eea.facetednavigation jquery
      [laulaz, boulch]

- Get collective.solr = 9.1.1 from buildout.smartweb/versions.cfg
  [boulch]

- imio.smartweb.locales 1.1.3

    - Add missing French translations (Cirkwi & image dimensions warning)
      [laulaz]

    - Migrate to Plone 6.0.2
      [boulch]

- imio.news.core 1.1.3

    - Add warning message if images are too small to be cropped
      [laulaz]

    - Migrate to Plone 6.0.2
      [boulch]

    - Fix reindex after cut / copy / paste in some cases
      [laulaz]

- imio.smartweb.common 1.1.4

    - Allow to add portal messages when content images are too small for cropping. This can be done dynamically on a view call with a single line of code: show_warning_for_scales(self.context, self.request)
      [laulaz]

    - Migrate to Plone 6.0.2
      [boulch]


1.2.1-quick (2023-03-08)
------------------------

- Develop collective.solr to fix an issue with image_scales metadata
  [mpeeters]


1.2.0 (2023-03-07)
------------------

- Migrate to Plone 6.0.2
  [boulch]

- imio.smartweb.locales 1.1.2

    - WEB-3848 : Add missing translations
      [boulch]

- imio.smartweb.common 1.1.3

    - WEB-3852 : Fix atom/syndication registry keys
      [boulch]


1.2 (2023-02-20)
----------------

- imio.news.core 1.1.2

    - Remove unused title_fr and description_fr metadatas
      [laulaz]

    - Remove SearchableText_fr (Solr will use SearchableText for FR)
      [laulaz]

- imio.smartweb.common 1.1.2

    - Call @@consent-json view on navigation root (instead of context)
      [laulaz]

    - Ensure Ajax requests are always uncached
      [laulaz]

- Update to Plone 6.0.0.2
  [laulaz]

- imio.smartweb.common 1.1.1

    - Allow to choose language for vocabulary term translation
      [laulaz]

    - Use bootstrap dropdown-toggle for fieldsets collapse icon on edit forms
      [laulaz]

    - Fix TinyMCE menu bar and format menu
      [laulaz]

    - Update widget.pt override from plone.app.z3cform.templates
      [laulaz]

    - Improve monkeypatch to fix TTW resource calling
      [laulaz]

    - Update buildout to get Plone 6.0.0 final
      [laulaz]

- imio.smartweb.locales 1.1

    - Add DE translations (with copied French sentences for now)
      [laulaz]

    - Update buildout to Plone 6.0.0 final
      [laulaz]

- imio.news.core 1.1.1
    
    - Add new descriptions metadatas and SearchableText indexes for multilingual
      [laulaz]

- imio.news.policy 1.1.2

    - Install and configure autopublishing (with 15 min tick subscriber)
      [boulch]

    - Remove obsolete TinyMCE override
      [laulaz]

    - Remove available languages (we don't need them anymore)
      [laulaz]

- imio.news.policy 1.1.1

    - Fix ugly/deprecated browserlayer Interface
      [boulch]

- imio.smartweb.common 1.1

    - Add monkeypatch to fix TTW resource calling See plone/Products.CMFPlone#3705
      [laulaz]

    - Uninstall collective.js.jqueryui
      [boulch]

    - Remove faceted deprecated bundles
      [boulch]

    - Migrate to Plone 6 : remove dexteritytextindexer, use new simplified resources registry, fix TinyMCE configuration and images scales, manual minimized js
      [laulaz, boulch]

- imio.news.policy 1.1

    - Update to Plone 6.0.0 final
      [boulch]

- imio.news.core 1.1

    - Update to Plone 6.0.0 final
      [boulch]


1.1 (2022-11-24)
----------------

- imio.news.core 1.0.1

    - Fix SearchableText index for multilingual
      [laulaz]

- imio.news.core 1.0

    - Add multilingual features: New fields, vocabularies translations, restapi serializer
      [laulaz]

- imio.news.policy 1.0

    - Add available languages to prepare for multilingual
      [laulaz]

    - Use collective.z3cform.select2 for taxonomy widget
      [laulaz]

    - Update buildout to use Plone 6.0.0a3 packages versions
      [boulch]

    - Add GenericSetup caching profile
      [sverbois]

- imio.smartweb.locales 1.0.8

    - Add missing French translations (Sendinblue, multilingual)
      [laulaz]

- imio.smartweb.locales 1.0.7

    - Add some directory fields translations
      [boulch]

    - Exclude profiles.zcml from translations
      [laulaz]

- imio.smartweb.common 1.0.10

    - Ignore batch related query parameters for search-filters endpoint
      [laulaz]

- imio.directory.common 1.0.9

    - Add helper method to get language from smartweb REST requests This is needed for multilingual authentic sources
      [laulaz]

    - Allow to translate vocabulary terms titles in search-filters endpoint This is needed for multilingual authentic sources
      [laulaz]

- imio.directory.common 1.0.8

    - MWEB-54 : Update TinyMCE : Add non breaking space option
      [boulch]

- imio.news.core 1.0a5

    - WEB-3757 : Automaticaly create some defaults newsfolders (with newsfolder subscription) when creating a new entity
      [boulch]

    - Add eea.faceted.navigable behavior on Entity & NewsFolder types
      [laulaz]


1.0.7 (2022-09-06)
------------------

- Blobs are now on filesystem.
  [bsuttor]

- imio.news.core 1.0a4

    - WEB-3726 : Add subjects (keyword) in SearchableText
      [boulch]


1.0.6-quick (2022-07-18)
------------------------

- Update pas.plugins.imio 2.0.6.
  [bsuttor]


1.0.5-quick (2022-07-14)
------------------------

- imio.news.core 1.0a3

    - Ensure objects are marked as modified after appending to a list attribute
      [laulaz]

    - Fix selected_news_folders on newsitems after creating a "linked" newsfolder
      [boulch]

- imio.smartweb.common 1.0.7

    - Add connection link in colophon
      [laulaz]

- imio.smartweb.common 1.0.6

    - Add ban_physicalpath method (taken from policy)
      [boulch, laulaz]

- imio.smartweb.common 1.0.5

    - Refactor rich description to retrieve html on a any description
      (from context or from other ways)
      [boulch]

- imio.smartweb.locales 1.0.6

    - Add Dutch translations files
      [laulaz]

    - Add faceted map translation
      [laulaz]

    - Add propose URLs translations
      [laulaz]

- imio.smartweb.locales 1.0.5

    - Add translation for Agent connection
      [laulaz]

- imio.smartweb.locales 1.0.4

    - Add translations for contact gallery
      [laulaz]

    - Add translations for post-it section
      [laulaz]


1.0.4 (2022-07-13)
------------------

- Update pas.plugins.imio 2.0.5, see https://github.com/IMIO/pas.plugins.imio/blob/2.0.5/CHANGES.rst
  [bsuttor]


1.0.3 (2022-05-03)
------------------

- imio.smartweb.locales 1.0.3

    - Add translation for image upload
      [laulaz]

    - Add translations for new icons
      [laulaz]

- imio.smartweb.locales 1.0.2

    - Add Hero banner related translations
      [laulaz]

- imio.smartweb.locales 1.0.1

    - Add missing translation for Local Manager & lead image portrait mode
      [laulaz]

- imio.smartweb.locales 1.0

    - Change 'minisite' to 'site partenaire' in French
      [laulaz]

    - Add icon field related translations
      [laulaz]

- imio.smartweb.locales 1.0a16

    - Fix translation
      [laulaz]

- imio.smartweb.locales 1.0a15

    - Add new icons translations (e-guichet & shopping)
      [laulaz]

- imio.smartweb.locales 1.0a14

    - Add social network translation
      [laulaz]

- imio.smartweb.locales 1.0a13

    - Add event dates related translations
      [laulaz]

- imio.smartweb.locales 1.0a12

    - Add e_guichet view and taxonomies instance behaviors translations
      [laulaz]

- imio.news.core 1.0a2

    - Use unique urls for images scales to ease caching
      [boulch]

    - Use common.interfaces.ILocalManagerAware to mark a locally manageable content
      [boulch]

    - Update buildout to use Plone 6.0.0a3 packages versions
      [boulch]

- imio.smartweb.common 1.0.4

    - Limit uploaded files sizes to 20Mo with JS (without reaching the server)
      [laulaz]

    - Add help text on lead image field also on edit forms
      [laulaz]

- imio.smartweb.common 1.0.3

    - Hide faceted actions
      [boulch]

- imio.smartweb.common 1.0.2

    - Hide unwanted upgrades from site-creation and quickinstaller
      [boulch]

    - Add local manager role and sharing permissions rolemap
      [boulch]

    - Add help text on lead image fields
      [boulch]

    - Fix privacy views JS calls (sometimes called on Zope root instead of Plone root)
      [laulaz]

    - Add Subject keywords to SearchableText index
      [laulaz]


1.0.2 (2022-03-29)
------------------

- Remove gunicorn timeout to allow long requests
  [laulaz]

- Switch collective.solr from auto-checkout to 9.0.0a6 pinned buildout.smartweb version
  [boulch]


1.0.1-quick (2022-03-17)
------------------------

- imio.smartweb.common 1.0.1

    - Allow readers, editors and reviewers to see inactive (expired) contents
      [laulaz]

- imio.smartweb.common 1.0.

    - Avoid traceback if @@get_analytics is called outside Plone site
      [laulaz]

- imio.smartweb.common 1.0a11

    - Load Analytics via JS call to avoid non-privacy aware caching
      [laulaz]

    - Change privacy views permissions to zope.Public
      [laulaz]

- imio.smartweb.common 1.0a10

    - Hide ical import related actions
      [laulaz]

- imio.smartweb.common 1.0a9

    - Update buildout to use Plone 6.0.0a3 packages versions
      [boulch]

    - Remove unneeded override: it has been included in plone.app.z3c.form
      See https://github.com/plone/plone.app.z3cform/issues/138
      [laulaz]

- Use https:// instead of git:// protocol
  See https://github.blog/2021-09-01-improving-git-protocol-security-github/
  [laulaz]


1.0 (2022-03-01)
----------------

- Use Gunicorn instead of Waitress.
  [bsuttor]

- Add py-spy for debugging.
  [bsuttor]

- Update buildout to use Plone 6.0.0a3 packages versions
  [boulch]


1.0a1 (2022-01-26)
------------------

- Initial release
  [boulch]
