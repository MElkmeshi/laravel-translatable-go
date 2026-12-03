---
title: Installation & setup
weight: 4
---

You can install the package with Go modules:

```sh
go get github.com/spatie/laravel-translatable-go@v0.1.1
```

Add the package explicitly in `bootstrap/app.go`:

```go
func Options() laravel.Options {
	return laravel.Options{Packages: []laravel.Package{
		translatable.New(func(cfg *translatable.Config) {
			cfg.Locale = "en"
			cfg.FallbackLocale = "en"
		}),
	}}
}
```

Import `github.com/spatie/laravel-translatable-go` and alias `go.laravel.com` as `laravel`.

## Making a model translatable

The required steps to make a model translatable are:

- Implement `translatable.Model` on your application-owned struct.
- Declare the translatable column names or nested paths in `TranslatableAttributes`.
- Store these attributes in JSON columns in your database.

Here's an example of a prepared model:

```go
package models

import (
	"fmt"
	"go.laravel.com/db"
)

type NewsItem struct {
	ID   int64        `json:"id"`
	Name db.JSON[any] `json:"name"`
	Meta db.JSON[any] `json:"meta"`
}

func (*NewsItem) TranslatableAttributes() []string {
	return []string{"name", "meta->description"}
}

func (n *NewsItem) TranslationAttribute(column string) (any, error) {
	switch column {
	case "name":
		return n.Name.V, nil
	case "meta":
		return n.Meta.V, nil
	default:
		return nil, fmt.Errorf("unknown JSON column %s", column)
	}
}

func (n *NewsItem) SetTranslationAttribute(column string, value any) error {
	switch column {
	case "name":
		n.Name.V = value
	case "meta":
		n.Meta.V = value
	default:
		return fmt.Errorf("unknown JSON column %s", column)
	}
	return nil
}
```

Create the `news_items` table in your application's migrations with `table.ID()`, `table.JSON("name")` and `table.JSON("meta")`. Use `model.Create(ctx, &newsItem)` for a new model and `model.Save(ctx, &newsItem)` for an existing model. No package-owned model or migration is required.

The adapter receives base column names, even for nested paths such as `meta->description`. Use `map[string]any` for JSON objects and `[]any` for lists.

## Configuration

The default locale and fallback come from `APP_LOCALE` and `APP_FALLBACK_LOCALE`, both English by default. Configuration callbacks override environment settings.

Use `translatable.ForModel(ctx, &newsItem)` to work with your model and the application's settings. `UsingLocale("nl")` changes the locale for that view, not for the whole application. See [handling missing translations](basic-usage/handling-missing-translations.md) to customize fallback behavior.
