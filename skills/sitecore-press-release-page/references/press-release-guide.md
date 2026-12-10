# WWW Press Release reference

| Item | Value |
|---|---|
| Newsroom root | `/sitecore/content/Marketing/WWW/Home/Company/Newsroom/Press Releases` |
| Newsroom root ID | `697331e3-35d7-4833-833f-8aecccc607bf` |
| Press Release Year Folder template | `4E0DD836-22E3-47AC-BC53-6EEA01037A62` |
| Press Release Month Folder template | `75EADE9F-62C4-47A3-AC8E-81985EEB46A6` |
| Press Release Page template | `68A90EB6-4A97-4D91-BE3E-87D362DFC78D` |
| WWW languages observed | `en`, `fr-FR`, `pt-PT`, `de-DE`, `es-ES`, `ja-JP`. Resolve the live list at use time. |

## Press release URLs

Use `/company/newsroom/press-releases/YYYY/MM/<slug>` for the source-language WWW route. For a proposal, use a readable, concise, lowercase slug with words separated by single hyphens. Choose a valid Sitecore item name that maps to it under WWW’s URL rules. Use unambiguous item names that produce the expected slug, and confirm a revised URL with the requester if their proposed value cannot be represented as written.

- **Preview URL:** `https://preview.sitecore.com/company/newsroom/press-releases/YYYY/MM/<slug>`
- **Live URL:** `https://www.sitecore.com/company/newsroom/press-releases/YYYY/MM/<slug>`

After saving, use the actual source-language route reported by Sitecore CMS metadata for both links. Report a route mismatch explicitly. If metadata is unavailable, share the two links based on the confirmed route and label the route unverified. The preview host is behind Cloudflare. Share the preview as a link only, with no visits, rendering, screenshots, or embedding. Never share a connector render URL or secret.

## Publish new date folders

Keep year and month folders outside workflow. Reuse existing folders that match the expected path and template. Publish only folders created for the current request, including any pending from an earlier attempt.

Use an authorized single-item publishing capability when available. The CMS Agent currently has no publishing command. When available, use the [Content Editor Publish Item wizard](https://doc.sitecore.com/sai/en/users/sitecoreai/manage-content/content-editor/publishing/publish-an-item-to-your-website.html) or an existing authorized [Sitecore Authoring and Management API connection](https://doc.sitecore.com/sai/en/developers/sitecoreai/content-modeling-and-presentation/sitecore-authoring-and-management-graphql-api/query-examples-for-management-operations.html#publish-an-item-to-the-edge). Select the exact folder ID and the live WWW publishing target. Use Smart publish for the newly created item, with subitems and related items deselected. Include the applicable folder language versions. When both folders are new, verify publication of the year before publishing the month. A folder is a content tree item and may have no public web route. Verify completion through the publishing result or the delivery target.

If publishing is unavailable or fails, report the exact folder path, which publish is pending, and how to complete it. The requested release may still be saved as an unpublished Draft. Flag that its parent folders need to be live before any later page publish. Report whether each new folder was published, pending, or unverified. Keep the Press Release page and its translations out of the folder publish.

## Publish the press release page

Use the confirmed release date and early-publish acknowledgment rules in the skill before trying any publish or any workflow action that can publish. Use the requester's existing authenticated Sitecore role. The requested version must satisfy the page's workflow and publishing requirements. If an authorized approval step is still needed, follow the normal workflow and report where it is waiting. Do not substitute an account with broader permissions or bypass workflow.

Verify the date folders are available on the live publishing target. With an authorized publishing capability, use Sitecore's single-item Publish Item controls or the existing authorized Sitecore API connection described above. Target the exact Press Release page and requested language versions, with subitems and related items deselected. The CMS Agent's draft-writing tools do not perform publication. If no authorized publish route is available, leave the page in its current state and direct the requester to the applicable Sitecore workflow or Publish Item control.

Confirm completion from the publish result or delivery target before reporting the page live. If publishing is pending or cannot be verified, say so. Use the Preview URL and Live URL handoff without opening the protected preview site.

## Field mapping

Use exact field keys and live definitions. Keep the inherited page design and other settings unless the request changes them.

| Field key | Sitecore type | Value |
|---|---|---|
| `ReleaseDate` | Date | Confirmed day as `YYYYMMDDT000000Z`, matching the observed WWW storage format. Verify the same calendar day in the saved CMS value and folder route. |
| `MainContent` | Rich Text | Release body as HTML. Preserve paragraphs, headings, lists, quotes and existing link labels. |
| `HeroHeadline` | Single-Line Text | Supplied title as plain text. |
| `HeroLead` | Rich Text in the live WWW template | Supplied lead, normally one short paragraph. Escape text appropriately and preserve intentional inline formatting. If the live definition changes to Single-Line Text, write plain text. |

Reuse the [ABM Base Page metadata field set](../../sitecore-abm-page/references/component-kit.md#seo--metadata-base-page): `MetadataTitle`, `MetadataDescription`, `MetadataKeywords`, `NoIndexNoFollow`, `OpenGraphTitle`, `OpenGraphDescription`, `ContentOwnership`, and `ContentType`. Preserve supplied metadata and derive missing textual SEO and social metadata from the final localized copy. Follow the live Press Release standard values for indexing, ownership, content type, and taxonomies. The verified Press Release standard values leave `NoIndexNoFollow` clear and use the **News** content type (`F4E745D2-6088-4613-B76F-A583B1951138`). Preserve these defaults unless the requester supplies an applicable override. Use verified IDs in the template's field formats. The ABM indexing and taxonomy defaults are specific to ABM.

## Existing links and editorial suggestions

Review every distinct link in the supplied copy, including hyperlinks in documents and plain URLs, before building. Keep the label and original destination for reporting. For public HTTP(S) links, check the destination and follow redirects to their final response. A confirmed 404 or 410, an invalid destination, or a confirmed redirect loop is broken. For native Sitecore links, use the item ID to verify the intended CMS target. For relative paths and fragments, check against the intended page or its supplied markup where possible. For a Sitecore target that exists in CMS but returns a public 404, flag the live link as unavailable and indicate that the target may be unpublished.

Keep confirmed broken links distinct from links that could not be verified because of sign-in, bot protection, network errors, or unavailable evidence. If a supplied URL points to the protected preview host, leave it unverified without requesting it. Report the label, original URL, final destination if relevant, and the finding. Suggest a verified replacement only when one is available. Preserve broken links in supplied copy unless the requester authorizes a fix.

- Keep valid internal links. For the WWW homepage, verify `/sitecore/content/Marketing/WWW/Home` using the CMS and use the homepage example below. For a non-root Sitecore.com link, use `get_page_path_by_live_url` and confirm the exact target CMS page and ID. Where a native link preserves the intended destination, convert its URL to `~/link.aspx?_id=<UPPERCASE-GUID-WITHOUT-BRACES-OR-HYPHENS>&amp;_z=z`. Preserve the link label, meaningful anchors and query parameters when supported. If the destination or an essential fragment or query behavior cannot be verified, preserve the supplied URL and flag it. A URL on a different host can be converted when it reliably resolves to the same confirmed Sitecore.com page.
- For HTTP(S) links that lead offsite, use `target="_blank" rel="noopener"`, preserving additional meaningful `rel` tokens. Preserve `mailto:`, `tel:`, and fragment-only destinations. Keep unrelated attributes and formatting. Avoid string replacements across the entire body when converting links.
- An unlinked mention is an editorial suggestion. Show the anchor text and the verified destination, and wait for the requester's authorization before inserting the link or editing the supplied wording.

Homepage example:

```html
<a href="~/link.aspx?_id=2A2830CA74164CB1ABFF816DC1C2688D&amp;_z=z">sitecore.com</a>
```

## About Sitecore

Compare the content and placement, allowing equivalent HTML spacing, links eligible for normalization, and faithful localization. Use this exact source block in English when the requester authorizes the addition or when writing an original draft:

```html
<h4>About Sitecore</h4><p>Sitecore is a global leader in AI-enabled digital experience software. Its next-generation platform, SitecoreAI, helps brands plan, create, personalize, and deliver content across every channel &mdash; websites, apps, social, and beyond. By unifying content management, customer data, and personalization into one intelligent system, it makes marketing faster, smarter, and more connected. At its core are agentic tools and studios that let marketers and developers collaborate with AI responsibly and effectively. Learn more at <a href="~/link.aspx?_id=2A2830CA74164CB1ABFF816DC1C2688D&amp;_z=z">sitecore.com</a>.</p><p>Media Contacts:<br />Dani McCarthy<br />Sitecore<br />dani.mccarthy@sitecore.com</p>
```
