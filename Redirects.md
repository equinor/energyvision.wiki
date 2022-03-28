## Same domain redirects
Redirects are handled through the Sanity CMS by creating a new redirect document.
All redirects created are permanent redirects.
To create a new redirect:

1. Type in the old slug without the domain, starting with `/`, in the `From` field. Example: `/this-is-an/example`
2. In the `To` field, select the Page that the redirect should link to

## Different domain redirects
Different domain redirects are handled in the DNS. There is a dedicated team responsible for doing so, and this can be request by creating a [new ticket](https://equinor.service-now.com/selfservice?id=sc_cat_item&sys_id=aa619ce6db062054b0a62b43059619fc) in 'service now'.

## Automatic redirects
All slugs ending with `.html` are automatically permanently redirected to the same slug without the `.html`. Example: `/this-is-another/example.html` is automatically redirected to `/this-is-another/example`

## For developers
Logic implemented in the file [_middleware.ts](https://github.com/equinor/energyvision/blob/3b8c72d5ee0654ed5e08910723fc2565db191dfa/web/pages/_middleware.ts)