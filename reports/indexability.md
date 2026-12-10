# Indexability Audit

- Site: `local`
- Date: 2026-12-10
- Near-duplicate cutoff: 0.75
- Scope: tracked `.html` files (repo is source of truth)

## Summary

| Metric | Count |
|---|---:|
| Pages | 4 |
| WORTHY | 0 |
| FIX-FIRST | 1 |
| NOT-INDEXABLE | 3 |
| Hard failures | 3 |

## Per-page

| URL | Score | Verdict | Failing checks |
|---|---:|---|---|
| `/` | 72 | NOT-INDEXABLE | canonical, sitemap, word_count, meta_description, structured_data |
| `/category/uncategorized/` | 68 | NOT-INDEXABLE | canonical, sitemap, word_count, title, meta_description, structured_data |
| `/hello-world/` | 78 | FIX-FIRST | sitemap, word_count, title, meta_description, structured_data |
| `/wp-json/` | 57 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, meta_description, structured_data |
