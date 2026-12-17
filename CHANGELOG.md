# Changelog

[//]: <> (
Types of changes
    Added for new features.
    Changed for changes in existing functionality.
    Deprecated for soon-to-be removed features.
    Removed for now removed features.
    Fixed for any bug fixes.
    Security in case of vulnerabilities.
)

## Unreleased

**Search**

- [Added] Support Contao 5.3 to 5.7 and 6.0 (PHP 8.1+, Contao 6 requires PHP 8.4+)
- [Added] Full-text search with its own Loupe index (SQLite, no external service), tolerant to typos, with phrases (`"…"`) and exclusion (`-word`)
- [Added] Meilisearch and Typesense as optional search engines (`pdir_site_search.engine`), own engines via `SearchEngineInterface`
- [Added] Results are filtered by language and domain; protected pages are only found by members of the allowed groups
- [Added] JSON endpoint `/search/results` with text excerpts and highlighted search terms

**Front end**

- [Added] Front end module and content element "Site search": search field with suggestions, operable by keyboard and screen reader
- [Added] Front end module "Site search: results": result page with pagination, also works without JavaScript
- [Added] Popular searches for an empty field, "Others also searched for" and "Did you mean …?" from the search log
- [Added] Optional click tracking with Matomo or Google Tag Manager
- [Added] JavaScript events `site-search:results` and `site-search:select` (cancelable)

**Index and back end**

- [Added] Pages are indexed by the Contao crawler, news entries optionally from the database (`pdir_site_search.sources.news`)
- [Added] Own sources via `DocumentProviderInterface` and `RecordProviderInterface`; the latter updates the index when a record is saved or deleted in the back end
- [Added] Console command `pdir:site-search:reindex`, also for single sources (`--source`)
- [Added] Hook `siteSearchIndexPage` to change the HTML of a page before it is indexed
- [Added] Back end module with index status, reindex buttons, most frequent searches and searches without results
- [Added] Anonymous search log without IP addresses or user IDs, entries are deleted after `log.retention_days` (default 90)
- [Added] Migration that cleans up `siteSearchBaseUrl` when updating from an earlier version
- [Added] German and English translations
- [Changed] The German back end label is now "Site-Search" instead of "Site-Suche"
- [Fixed] Back end module: headings, texts and tables share the same left edge, numbers are right-aligned and the reindex button looks like a button again
- [Fixed] Index errors in the back end (reindex button, saving or deleting a record) are written to the system log as the message promises, with the trace in `var/logs`; a failed reindex also shows the reason
