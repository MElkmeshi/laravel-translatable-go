---
title: Querying translations
weight: 5
---

Store translations in JSON columns so you can query individual locales:

```go
func englishNews(ctx context.Context) ([]NewsItem, error) {
	return model.Query[NewsItem]().WhereEq("name->en", "Name in English").Get(ctx)
}
```

If you want to query records based on locales, use `WhereLocale` or `WhereLocales` as native model scopes:

```go
func translatedNews(ctx context.Context) ([]NewsItem, error) {
	return model.Query[NewsItem]().
		Scope(translatable.WhereLocales[NewsItem]("name", []string{"en", "nl"})).
		Get(ctx)
}
```

This returns news items with a name in English or Dutch. Use `WhereLocale[NewsItem]("name", "en")` for English only.

To query records based on a locale's value, use `WhereJSONContainsLocale` or `WhereJSONContainsLocales`:

```go
func matchingNews(ctx context.Context) ([]NewsItem, error) {
	return model.Query[NewsItem]().
		Scope(translatable.WhereJSONContainsLocale[NewsItem](
			"name", "en", "Name in English", "=",
		)).
		Get(ctx)
}
```

To search for a partial value in one or more translated columns across locales, use `WhereTranslationLike`:

```go
func searchNews(ctx context.Context) ([]NewsItem, error) {
	return model.Query[NewsItem]().
		Scope(translatable.WhereTranslationLike[NewsItem](
			[]string{"name", "meta->description"}, "news", []string{"en", "nl"},
			*translatable.From(ctx),
		)).
		Get(ctx)
}
```

The scope matches any requested column and locale, grouped so it can be combined with other constraints. It searches translated values, not locale keys.

When locales are nil, it uses `Config.Locales`, falling back to `Config.Locale`. Explicit locales override these defaults. Passing empty columns or a non-nil empty locales slice matches no records.

Unicode case conversion depends on your database and collation. SQLite's built-in case folding only converts ASCII characters, so non-ASCII letter case must match on SQLite.

Search values are bound as parameters and wrapped in `%` wildcards. Any `%` and `_` retain their SQL LIKE wildcard meaning. An empty search matches non-null translated values. Columns and locales should be application-defined, not taken directly from untrusted input.
