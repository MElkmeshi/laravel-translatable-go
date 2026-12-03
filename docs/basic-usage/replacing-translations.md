---
title: Replacing translations
weight: 3
---

You can replace all translations for a single key using `ReplaceTranslations`:

```go
func replaceNames(ctx context.Context, newsItem *NewsItem) error {
	translations := translatable.ForModel(ctx, newsItem)
	if err := translations.SetTranslations(ctx, "name", map[string]any{
		"en": "Hello", "es": "Hola",
	}); err != nil {
		return err
	}
	if err := translations.ReplaceTranslations(ctx, "name", map[string]any{
		"en": "Hello",
	}); err != nil {
		return err
	}
	return model.Save(ctx, newsItem)
}
```

After replacement, only the English translation remains. `SetTranslations` merges locales, while `ReplaceTranslations` removes the old translations first.
