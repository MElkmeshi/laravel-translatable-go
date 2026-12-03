---
title: Validating translations
weight: 6
---

If you want to validate a translated attribute for uniqueness before saving or updating the database, query the relevant locale's JSON value. Exclude the current model ID when updating.

The PHP package recommends `laravel-unique-translation`. That extension does not run in Go, so use your application's validation rules and database constraints instead.
