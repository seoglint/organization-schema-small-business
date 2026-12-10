# How to add Organization schema to a small business website

Use this example to describe an online business on its homepage. If customers visit a physical location, check whether a more specific type such as [Bakery](https://schema.org/Bakery) fits the business.

## Check your homepage first

Run the published homepage through the [Schema Markup Validator](https://validator.schema.org/). If your CMS already publishes an organization record, update it there. Check your theme and custom snippets if you see conflicting names.

## Minimal JSON-LD example

Cedar Design Studio is fictional. Replace the business name and both example URLs before adding this script to the homepage. If the business already has a stable identifier, reuse it.

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "@id": "https://example.com/#organization",
  "name": "Cedar Design Studio",
  "url": "https://example.com/"
}
</script>
```

The `url` points to the business homepage. The `@id` lets other records refer to the same business. For example, an Article record can identify its publisher with this property:

```json
"publisher": { "@id": "https://example.com/#organization" }
```

## Test the live site after a rebrand

- [ ] Compare the published `name` with the public name in the header.
- [ ] Open the `url` and verify that it leads to the business homepage.
- [ ] If you include `logo`, open the image URL and check the artwork.
- [ ] Follow each `sameAs` link and confirm the business controls the profile.
- [ ] Check for conflicting names under the same identifier.
- [ ] Test one blog post and verify its publisher reference.

A validator can accept both “Cedar Studio” and “Cedar Design Studio” as text. If both names appear after a rebrand, search your theme and plugin settings for the old name or logo filename. Correct the source, publish, and retest the live URL.

## Further reading

- [SEOGlint guide to generating Organization schema for a small business](https://www.seoglint.com/blog/organization-schema-generator-small-business.html)
- [Google’s Organization structured data documentation](https://developers.google.com/search/docs/appearance/structured-data/organization)
