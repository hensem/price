# Changelog

## [2026-09-29]

### Added
- `stale_months` column on `item` table — per-item override for stale price threshold; falls back to `PRICE_STALE_MONTHS` in `config_price.php` if null
- Stale Month indicator beside the item dropdown in Price tab — shows value and **(Default)** if using the config fallback
- Date column in price table is now sortable (defaults to newest first)
