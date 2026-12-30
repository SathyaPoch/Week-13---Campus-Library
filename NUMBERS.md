# Week 13 extra: my numbers

Fill in "Before" in Part A, and "After" in Part E.

| What | How | Before | After |
| --- | --- | --- | --- |
| SQL queries for one `GET /books` | `X-Query-Count` header (DevTools, Network, Headers) | 14 | |
| Q1 time, plan | `npm run explain` in `api/` | 2.11 ms / SCAN books| 0.11 ms ,  SEARCH books USING COVERING INDEX books_genre_title (genre=?) |
| Q2 time, plan | `npm run explain` | 1.69 ms / SCAN books , USE TEMP B-TREE FOR ORDER BY | 0.01 ms ,  SCAN books USING COVERING INDEX books_title |
| Q3 time, plan | `npm run explain` | 2.08 , SCAN books , USE TEMP B-TREE FOR ORDER BY  | 0.01 ms ,  SEARCH books USING COVERING INDEX books_genre_title (genre=?)|
| Q4 time, plan | `npm run explain` | 3.02 ms , SCAN books | 2.12 ms ,  SCAN books USING COVERING INDEX books_title |
| Bytes of `GET /books?pageSize=50` | `curl` with `Accept-Encoding: gzip` (handout, Part A) | 7861 | 1352 |
| First download: `index-….js` | `npm run build` in `web/` (size and gzip size) | 348.41 kB , gzip :59.53 kB | |
| List page: Performance / Accessibility / Best practices / SEO | Lighthouse, Desktop | 100/90/100/92| |
| List page: LCP / CLS | Lighthouse, Desktop | 0.4 s / 0.125|  0.4 s / 0 |
| Book page (`/books/1`): the 4 scores | Lighthouse, Desktop | 75 / 90/ 100 / 92| |

Problems Lighthouse showed on the list page (Part A):

1. Background and foreground colors do not have a sufficient contrast ratio . 
2. <html> element does not have a [lang] attribute <html>
3. Document does not have a meta description

Problems that only the keyboard test showed (Part E):

1.
2.
