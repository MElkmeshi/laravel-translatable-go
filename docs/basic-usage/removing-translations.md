---
title: Removing translations
weight: 2
---

You can forget a translation for a specific field using `ForgetTranslation`:

```go
func forgetDutchName(ctx context.Context, newsItem *NewsItem) error {
	translations := translatable.ForModel(ctx, newsItem)
	if err := translations.ForgetTranslation(ctx, "name", "nl"); err != nil {
		return err
	}
	return model.Save(ctx, newsItem)
}
```

You can forget all translations for a specific locale:

```go
func forgetDutch(ctx context.Context, newsItem *NewsItem) error {
	translations := translatable.ForModel(ctx, newsItem)
	if err := translations.ForgetAllTranslations(ctx, "nl"); err != nil {
		return err
	}
	return model.Save(ctx, newsItem)
}
```
