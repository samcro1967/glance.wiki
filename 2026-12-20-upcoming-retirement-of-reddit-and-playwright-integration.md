# Upcoming Retirement of Reddit and Playwright Integration

Due to Reddit's ongoing restrictions on third-party data access, we are planning to retire the Reddit widget and its associated runtime Playwright browser integration from this Glance fork.

## Why are these features being retired?

Reddit has announced the following changes:

- November 13, 2026 — Native RSS feed support discontinued.
- January 12, 2027 — Phased removal of public Data API access begins.
- March 2027 — Remaining public Data API access ends.

These changes make reliable, sustainable Reddit integration increasingly impractical for self-hosted dashboards.

Despite considerable development effort to maintain Reddit connectivity, continuing to support increasingly fragile access methods is no longer a practical long-term solution.

## What will be retired?

- The built-in Reddit widget.
- Reddit-specific authentication, proxy and request-routing options.
- Runtime Playwright browser integration.
- Playwright-backed Reddit RSS and Atom retrieval.
- The associated global Playwright configuration.

## What will remain supported?

- Standard RSS and Atom feeds.
- RSS article inclusion and exclusion filtering.
- All unrelated dashboard widgets.
- General HTTP proxy and resource proxy functionality.
- Bookmark links to Reddit communities.

The retirement of Reddit integration does not mean the retirement of RSS support in Glance.

## What should users do?

Before upgrading to a release that implements these changes:

- Review your configuration for widgets using `type: reddit`.
- Review RSS widgets containing Reddit feed URLs or `use-playwright` settings.
- Review the top-level `playwright` configuration.
- Consider replacing Reddit widgets with bookmarks or independently supported content feeds.
- Review any dedicated Playwright containers used solely for Glance's Reddit integration.

Further migration guidance will accompany the release implementing these changes.

## Looking ahead

Development will continue to focus on reliable, maintainable integrations and improvements to the Glance dashboard experience.

Thank you for your understanding and continued support.

## References

- [Reddit's November 10, 2026 announcement](https://support.reddithelp.com/hc/en-us/articles/55472297340308-Changelog-November-10-2026)
- [Upstream Glance Reddit discussion](https://github.com/glanceapp/glance/issues/1016)
- [Dynacat Reddit discussion](https://github.com/Panonim/dynacat/issues/236)

---

[View all announcements](Announcements)