# Craft CMS + Datastar example files

This repository contains example files for the [Craft CMS](https://craftcms.com/) + [Datastar](https://data-star.dev/) integration using the [Datastar Craft CMS plugin](https://plugins.craftcms.com/datastar?craft5). The repo is a companion to the blog post [Unlocking real-time reactive search in Craft CMS with Datastar](https://supergeekery.com/blog/unlocking-real-time-reactive-search-in-craft-cms-with-datastar) on SuperGeekery.

## What's included

- `config/datastar.php` - The Datastar configuration file for Craft CMS.
- `templates/*` - The templates used in the example.

## Security fix, December 2026

Earlier versions of these templates had a cross-site scripting (XSS) hole. If you copied them, update your copy.

The search phrase from the URL went into JavaScript unescaped. In the search results templates (v2 to v5) it was inside a backtick template literal for the page title, so a crafted search link such as `?phrase=${...}` ran script on your site. In v5 the `sections` value from the URL also went into `data-signals` unquoted and unchecked.

The fix, in every template:

- Values from the request that go into JavaScript use Twig's JavaScript escaper and plain quotes, never backticks: `'{{ phrase|e('js') }}'`.
- `data-signals` is built from a Twig hash with `json_encode`, so every value is encoded: `data-signals="{{ {phrase: phrase, sections: sections}|json_encode }}"`.
- `sections` only accepts the values `'0'`, `'1'` and `'2'`; anything else falls back to `'0'`.

Treat anything from the URL or from Datastar signals as untrusted input. See the Datastar [security reference](https://data-star.dev/reference/security).

## Helpful links

- [Datastar Getting Started documentation](https://data-star.dev/guide/getting_started).
- [Datastar Craft CMS plugin documentation](https://putyourlightson.com/plugins/datastar).
- [Craft CMS documentation](https://craftcms.com/docs)
- [SuperGeekery blog posts about Craft CMS](https://supergeekery.com/search?phrase=craft+cms&sections=0)
