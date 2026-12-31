# Deprecating a Data Package

Deprecation enables data authors to discourage the continued use of a data package, in favor of a better alternative. It's typically applied when data issues cannot be resolved through a [data package update](/templates/resources/updating-a-data-package.md), or when maintenance of a data package has moved to a new [data package series](/templates/resources/the-data-package.md#versioning-data-packages). 

Deprecation involves posting a prominent notification of the change and removal of the data package from the EDI search index. This "soft delete" hides the data package from new potential users but keeps it accessible to existing users that already have a direct link (e.g. DOI). In essence, this discourages use while preserving the persistence and immutability required by Open Data and Reproducible Research.

> Note, only under extreme circumstances do we completely remove a data package from existence. Such situations are handled carefully on a case-by-case basis.

[TOC]

## Step 1 - Notify users about the deprecation

Notify users about the deprecation by adding "DEPRECATED" in both the title and abstract of the data package metadata. Also, in the first paragraph of the abstract, describe the reasons for the change and any links to superseding data packages. Our [support of Markdown](/templates/news/news-20210430.00.md) in title and abstract text provides some liberty with sizing and formatting (e.g., bold).

> Tip: Use the [Metadata Previewer](https://portal.edirepository.org/nis/metadataPreviewer.jsp) to see how the changes will render in the EDI Portal before publishing.

An example data package deprecation notice:

<img class="screen-shot" src="/static/images/deprecation-notice.png" alt="Deprecation notice" width="85%">

Once the metadata edits are complete, the changes will have to be uploaded via [data package update](/templates/resources/updating-a-data-package.md).

## Step 2 - "Soft delete" the data package

Execute a "soft delete" of the data package. Any data package owner can perform this operation using [cURL](https://en.wikipedia.org/wiki/CURL) or another HTTP-based application that can send a `DELETE` request. The delete method is described in the [REST API documentation](https://pasta.lternet.edu/package/docs/api#DELETE%20:%20/eml/%7Bscope%7D/%7Bidentifier%7D). Note that the entire series will be "soft deleted", so use only the data package scope and identifier in the `DELETE` request.

Authenticate the request with an IAM [API Access Key](/user-guides/working-with-access-keys) passed as the `?key=` query parameter (see [Working with API Access Keys](/user-guides/iam#working-with-api-access-keys)):

```bash
curl -X DELETE 'https://pasta.lternet.edu/package/eml/<SCOPE>/<IDENTIFIER>?key=<ACCESS_KEY>'
```

For example, the command

```bash
curl -X DELETE 'https://pasta.lternet.edu/package/eml/knb-lter-nin/7?key=ACCESS_KEY_GOES_HERE'
```

will "soft delete" all data package revisions of the **knb-lter-nin.7** series in the EDI production environment. Replace `ACCESS_KEY_GOES_HERE` with your API Access Key (or a scoped group access key with sufficient privileges). You may also perform a "soft delete" in the EDI staging environment by replacing `pasta.lternet.edu` with `pasta-s.lternet.edu` in the URL.

> Existing legacy EDI LDAP accounts remain supported via HTTP basic authentication (`curl --user 'uid=<USER>,o=EDI,dc=edirepository,dc=org:<PASSWORD>' -X DELETE '<URL>'`).

> Please [contact us](/templates/support/contact-us.md) if you need help deleting a data package.
