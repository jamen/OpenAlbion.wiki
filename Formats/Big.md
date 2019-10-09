A BIG file starts with a header

| Field         | Length | Description              |
|---------------|--------|--------------------------|
| `magicNumber` | 4      | Should be `"BIGB"`       |
| `version`     | 4      | File's version number    |
| `bankOffset`  | 4      | Offset where banks start |
| `unknown1`    | 4      | Unknown                  |

Work in progress.