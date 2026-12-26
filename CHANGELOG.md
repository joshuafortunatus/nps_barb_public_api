# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Added
- `park_images_json` on `/parks` and `/parks/{park_code}`: every park image (url, title, caption, alt_text, credit) as a JSON array string, lead image first
- Fee, pass and timed-entry fields on `/parks` and `/parks/{park_code}`: `is_fee_free_park`, `is_interagency_pass_accepted`, `entrance_fee_description`, `entrance_pass_description`, `entrance_fees_json`, `park_passes_json`, `has_timed_entry`, `timed_entry_heading`, `timed_entry_description`, `is_parking_fee_possible`, `paid_parking_heading`, `paid_parking_description`, `parking_details_url`
- `/webcams`, `/parking-lots`, `/road-events` and `/photos` endpoints, each filterable by `park_code`
- `/parking-lots`: `operating_hours_json` (weekly hours with current/upcoming exceptions), `ada_facilities_description`, `ada_van_accessible_spaces`, `ada_step_free_spaces`
- `/photos` returns public-domain photos only, paged with `limit` (max 200) and `offset`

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