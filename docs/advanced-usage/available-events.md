---
title: Available events
weight: 1
---

Right after calling `SetTranslation`, a `translatable.TranslationHasBeenSetEvent` is dispatched through Laravel's event system. It contains the actual model and the key, locale, old value and new stored value:

```go
type TranslationHasBeenSetEvent struct {
	Model              Model
	Key, Locale        string
	OldValue, NewValue any
}
```

Register listeners with Laravel's `laravel.Listen`. The event describes a translation assignment, not a database save. Save the model explicitly afterward.
