# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Added
- `park_images_json` on `/parks` and `/parks/{park_code}`: every park image (url, title, caption, alt_text, credit) as a JSON array string, lead image first

## [1.0.0] - 2026-01-09

### Added
- Initial release of BARB API
- Parks endpoint with full park details
- Activities endpoint
- Alerts endpoint with emergency filtering
- Campgrounds endpoint
- Events endpoint
- Hikes endpoint
- Places endpoint
- Tours endpoint
- Boundaries endpoint with GeoJSON support
- Interactive API documentation at /docs
- Deployed to Google Cloud Run