---
title: Customize the toArray method
weight: 1
---

Laravel Go serializes the model's raw locale maps by default. To customize what is returned for translatable attributes, use a presentation map:

```go
func translatedAttributes(ctx context.Context, newsItem *NewsItem) (map[string]any, error) {
	return translatable.ForModel(ctx, newsItem).UsingLocale("nl").ToArray(ctx, true)
}
```

Passing true replaces translation maps with current-locale values. Other serialized fields are preserved. Attributes omitted by the model's JSON serialization are not added back.

You can share a presentation function between your models. Use its returned map for responses, not persistence. The model's raw translations remain unchanged.
