# JSON Helper

The `JSON` static class exposes a single method: `print`.
This takes three arguments:

- `template`: a template name;
- `content`: a JSON Serializable object;
- `extras`: (optional) an associative array of couples `<key, method_name_or_value>`.

The resulting json will have this structure:

```json
{
    "template": "{ the passed template name }",
    "data": {
        // [ the serialization of the passed content ]
    }
}
```

This is useful to print a `Malini\Post` or a `Malini\Archive` as a json with the structure above.

The `$extras` argument is an associative array; every value can either be:

1. the name of a method of `$content`;
2. a valid `callable`;
3. directly a value.

The `JSON` helper will look what's `$method_name_or_value` exactly in the order specified above.

So calling:

```php
JSON::print(
    "my-template",
    $a_malini_post,
    [
        'post_meta'         => 'getAllCustom',
        'example'           => function() {
            return 'example_callback';
        },
        'scalar_example'    => 'simple_scalar_example'
    ]
);
```

Will give us something like:

```json
{
    "template": "my-template",
    "data": {
        // [ the result of the (Malini\Post) -> toObject() method ]
    },
    "post_meta": {
        // [ the result of the (Malini\Post) -> getAllCustom() method ]
    },
    "example": "example_callback",
    "scalar_example": "simple_scalar_example"
}
```

This is useful to add extra data; for example if `$content` is a `Malini\Archive` we can call the `paginationData` method to retrieve the data relative to the pagination.

Full example:

```php
JSON::print(
    'book',
    malini_archive()
      ->paginate(2)
      ->decorate('post'),
    [
      'pagination' => 'paginationData'
    ]
  );
```

Gives us:

```json
{
    "template": "book",
    "data": [
        // ... the posts
    ],
    "pagination": {
        "total": 63,
        "per_page": 10,
        "current_page": 1,
        "last_page": 7,
        "next_page": 2,
        "prev_page": null,
        "current_link": "http://cms.malini.test/book/",
        "last_link": "http://cms.malini.test/book/page/7/",
        "next_link": "http://cms.malini.test/book/page/2/",
        "prev_link": null,
        "pages": {
            "1": "http://cms.malini.test/book/",
            "2": "http://cms.malini.test/book/page/2/",
            "3": "http://cms.malini.test/book/page/3/"
        }
    }
}
```