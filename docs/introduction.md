---
title: Introduction
weight: 1
---

This package makes Laravel Go models translatable. Translations are stored as JSON. There is no extra table needed to hold them.

Once your model implements `translatable.Model`, you can do these things:

```go
func translate(ctx context.Context, newsItem *NewsItem) error {
    translations := translatable.ForModel(ctx, newsItem)
    if err := translations.SetTranslations(ctx, "name", map[string]any{
        "en": "Name in English",
        "nl": "Naam in het Nederlands",
    }); err != nil {
        return err
    }
    return model.Save(ctx, newsItem)
}
```

Import `context`, `github.com/spatie/laravel-translatable-go` and `go.laravel.com/model`. `NewsItem` is your application model. Read the current locale with `GetAttribute(ctx, "name")`, or Dutch without fallback with `GetTranslation(ctx, "name", "nl", false)`. Both return a value and an error.

Start with [installation and setup](installation-setup.md), then read [getting and setting translations](basic-usage/getting-and-settings-translations.md).
