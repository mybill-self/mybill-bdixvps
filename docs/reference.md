# BDIX VPS integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: infrastructure provider
- Slug: `bdixvps`
- Class: `Modules\Providers\Bdixvps\BdixvpsProvider`
- Installed path: `modules/providers/bdixvps/BdixvpsProvider.php`

## Settings

- `email` (text), required — Account Email
- `api_key` (password), required — API Key. Dashboard → API Keys. Starts with bdix_live_.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
