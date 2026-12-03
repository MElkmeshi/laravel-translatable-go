---
title: Usage with factories
weight: 1
---

A small helper for making translations is available for factories and ordinary application code:

```go
func bilingualNames() (map[string]any, error) {
    return translatable.FactoryTranslations([]string{"en", "nl"}, []any{"English", "Dutch"})
}
```

Import `github.com/spatie/laravel-translatable-go`. The helper repeats scalar or object values for every locale. Pass `"English"` instead of the list to use that value for both locales. A `[]any` supplies one value per locale. Different list lengths return an error. Duplicate locales retain the last supplied value. Repeated objects share their Go map value, so copy before mutating one locale independently.

## In a factory

For fixed values, a locale map needs no helper or error handling:

```go
var NewsItems = factory.New(func(f *factory.Faker) models.NewsItem {
    return models.NewsItem{Name: db.NewJSON[any](map[string]any{
        "en": "News",
        "nl": "News",
    })}
})
```

Import `go.laravel.com/db`, `go.laravel.com/factory` and your own models package. For dynamic lists, validate the helper's returned error before creating a factory state. The helper and direct maps prepare raw storage and do not dispatch translation-set events or invoke translation mutators. Native model creation hooks still run when you persist the model.
