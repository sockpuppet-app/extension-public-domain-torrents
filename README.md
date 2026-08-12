# Public Domain Torrents extension

A Sockpuppet tracker extension. It holds one definition for the film archive
at `www.publicdomaintorrents.info`.

This repository contains data, not code. Sockpuppet reads the manifest and the
definition and drives them with its own engine. Nothing here runs.

## What it does

The site publishes one catalog page and offers no search endpoint, so the
definition reads the catalog and filters the parsed titles against the query.
Each result links to a detail page. The `.torrent` link is fetched only when
somebody picks a result, which is one request instead of one per row.

A detail page offers the same film in several encodings. The definition takes
the full DivX AVI, and falls back to any `.torrent` the page has when there is
no AVI. The site authors these links as `http`. The host answers `https`, so
the definition rewrites the scheme rather than starting a request in the clear.

## Hosts

| Host | Why |
| --- | --- |
| `www.publicdomaintorrents.info` | The catalog and the detail pages. |
| `www.publicdomaintorrents.com` | The detail pages link their `.torrent` files here. |

The tracker named inside a downloaded `.torrent` file is a third host. Your
BitTorrent client contacts it, not this extension, so it is not a permission
this package asks for.

## About the films

This repository makes no claim about the copyright status of anything the site
lists, and it does not verify any of it.

The site states its own position: "ALL MOVIES LISTED HERE ARE BELIEVED TO BE IN
THE PUBLIC DOMAIN!" That is a belief the operator holds, not a certification,
and the operator says so by offering a correction route. The site's own words
for how a work becomes public domain are that works reach a certain age, or an
owner does not renew a copyright.

If you believe something the site lists is not in the public domain, the site
asks you to tell it. Use the "click HERE" link on
`https://www.publicdomaintorrents.info/`, which opens its correction form. The
site has removed titles this way before, and says so on its front page.

If you believe this repository itself is wrong about something, open an issue
here. This repository can only change what it says. It cannot change what the
site lists.

## Installing it

In Sockpuppet, open Settings, then Trackers, and enter this repository's URL.
Sockpuppet shows the exact commit, the hosts, and everything else the package
would be allowed to do before anything is installed.

## Checking it

The validator ships with the Sockpuppet server and makes no network request:

```
dotnet run --project server/tools/Sockpuppet.ExtensionValidator -c Release -- <path-to-this-checkout> --json
```

It exits 0 for a valid package, 1 when the package has errors, and 2 when the
tool was used wrongly. Continuous integration in this repository runs it on
every push.

## License

MIT. See [LICENSE](LICENSE). The manifest and the definition were written from
direct observation of the public site. Neither is copied from a third-party
definition set.
