# Deploying the arks.org site

## Updating Content

The source for the content of the `arks.org` site is Jekyll rendered Markdown held in the [arks-org/arks.github.io](https://github.com/arks-org/arks.github.io) repository. Hence, content edits are performed on the github site then pulled into the arks.org site. The current (late 2023) procedure can be summarized as:

1. Update content on the main branch of `arks-org/arks.github.io`. See [Content Editing](content).
2. Update the `arks.github.io` submodule in `CDLUC3/arksorg-site` and bump the version number of `arksorg-site`.
3. Update the version number in the hiera configuration.
4. Run puppet to update the site on the `arks.org` servers.


## Updating the Resolver Configuration

The resolver configuiration uses the NAAN registry data to associate a NAAN with a downstream resolver service. As NAAN entries are added or edited in the registry, it is necessary to update the `arks.org` resolver configuration to reflect the authoritative information held in the NAAN registry. The current (late 2023) procedure is automated and can be summarized as:

1. An edit is made to the private NAAN registry
2. The public NAAN registry is updated (automated by GitHub action)
3. The arks.org service checks for changes and adjusts the configuration accordingly (automated by cron)

> [!NOTE] 
> There is currently (late 2023) a dependency on EZID to retrieve the list of NAANs managed by EZID. The resolver service forwards to EZID for resolution of those NAANs instead of relying on the information contained in the NAAN registry. This is necessary because EZID partitions individual NAANs into shoulders, and each shoulder may have a different resolution target.


## Updating the Resolver Application

The `arks.org` site uses the [CDLUC3/resolver](https://github.com/CDLUC3/resolver) application for resolving ARK identifiers. The `resolver` application is currently (late 2023) deployed as a submodule in the `CDLUC3/arksorg-site` repository. The procedure for updating the `resolver` application in `arks.org` can be sumamrized as:

1. Create a new release of `resolver`
2. Update the `resolver` submodule in `CDLUC3/arksorg-site` and update the version of `arksorg-site`.
3. Update the version number in the hiera configuration.
4. Run puppet to update the service on the `arks.org` servers.

