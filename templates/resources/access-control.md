# Permissions on a Data Package

Data package permissions are managed through the [Identity and Access Manager (IAM)](/user-guides/iam), which lets you inspect and update access without re-uploading an EML file. Permissions follow a tiered model with four levels: **Reader**, **Editor**, **Owner**, and **None**. For step-by-step instructions, see [Working with Permissions](/user-guides/working-with-permissions).

[TOC]

## Checking permissions

Use the **Permissions** page in [IAM](https://auth.edirepository.org) to inspect the current permissions on a data package (see [Working with Permissions](/user-guides/working-with-permissions#steps)).

You can also inspect the initial access control rules recorded in the EML metadata file:

1. Go to the [full metadata page](/resources/data-package-pages) of the data package.
2. Click the **View EML as XML** button at the lower left-hand corner of the page.
3. Search for the `<access>` element in the EML XML.
4. Each `<allow>` element nested within `<access>` represents a user ID and the associated permissions. In the example below, the users `EDI` and `USER_1` have permissions set to `all` (i.e. read and write) and the user `public` (i.e. the general public) has only read permission.

<img class="screen-shot" src="/static/images/eml-allow-list-3-users.png" width="65%">

### Identifying legacy EDI account principals

In EML `<access>` elements, legacy EDI LDAP accounts are identified by the structure of the value in the `<principal>` element:

```uid=[USER_NAME],o=EDI,dc=edirepository,dc=org```

where `USER_NAME` is the legacy EDI user ID. For example, the following allow elements represent other identity formats rather than legacy EDI LDAP accounts:

<img class="screen-shot" src="/static/images/eml-allow-list-2-non-edi-users.png" width="65%">

where the first principal is an [ORCID](https://orcid.org/) and the second is an email address. ezEML writes these principal values based on the credentials used to sign in. For ongoing access management across Google, GitHub, Microsoft, and ORCID identities, use [IAM](/user-guides/iam#working-with-resource-permissions).

## Changing permissions

The recommended way to add, update, or remove permissions on a published data package is through [IAM](/user-guides/working-with-permissions), which takes effect without publishing a new revision.

For initial-publish access control lists (or when managing legacy EML `<access>` entries directly), the EML metadata can be modified using one of the following approaches:

### ezEML

1. Login to your ezEML account.
2. [Fetch the data package from the EDI data repository](https://ezeml.edirepository.org/static/user_guide/fetch.pdf).
3. Go to the **Data Package ID** page, and increment the data package [version number](/templates/resources/the-data-package#data-package-identifier) by 1.
4. Download the EML file.
5. Open the EML file in a text editor.
6. Search for the `<access>` element.
7. Each `<allow>` element nested within `<access>` represents a user ID and the associated permissions. In the example below, the users `EDI` and `USER_1` have permissions set to `all` (i.e. read and write) and the user `public` (i.e. the general public) has only read permission.
 
<img class="screen-shot" src="/static/images/eml-allow-list-3-users.png" width="65%">
   
8. To add a new user `USER_2` with `all` permissions, simply copy and paste an existing `<allow>` element and modify the `uid` to `USER_2` and the permission to `all`. The revised `<access>` element should look like the following:
 
<img class="screen-shot" src="/static/images/eml-allow-list-4-users.png" width="65%">
   
9. To remove a user, delete the `<allow>` element for that user.
10. Save the file.
11. Proceed to the publishing section below.

### EMLassemblyline

Add multiple users to the access control rules via the `user.id` parameter of the `make_eml()` function. For more information, see the associated [documentation](https://ediorg.github.io/EMLassemblyline/reference/make_eml.html).

## Publishing updates

For EML `<access>` edits, the revised EML metadata will need to be uploaded to the EDI Data Portal for the changes to take effect (permission updates made in IAM take effect without re-uploading EML). For more information see the section on [publishing edited data and metadata](/templates/resources/updating-a-data-package#publishing-edited-data-and-metadata).



