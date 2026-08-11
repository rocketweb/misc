# APSB26-92 - Adobe Commerce August 2026 security release

Adobe's isolated security patches for the August 2026 release, repackaged as per-package composer
patches for [cweagans/composer-patches](https://github.com/cweagans/composer-patches).

At the time of writing the Adobe KB page for APSB26-92 is not published. The individual patch files
are already on `repo.magento.com`, and the six archives below were downloaded from there.

## Pick your version

| Magento | Folder | Source archive | Patch files |
|---|---|---|---|
| 2.4.9 | `2.4.9/` | `patch/2-4-9-aug-2026.zip` | 8 |
| 2.4.8-p5 | `2.4.8-p5/` | `patch/2-4-8-p5-aug-2026.zip` | 8 |
| 2.4.7-p10 | `2.4.7-p10/` | `patch/2-4-7-p10-aug-2026.zip` | 10 |
| 2.4.6-p15 | `2.4.6-p15/` | `patch/2-4-6-p15-aug-2026.zip` | 9 |
| 2.4.5-p17 | `2.4.5-p17/` | `patch/auth/2-4-5-p17-aug-2026.zip` | 7 |
| 2.4.4-p18 | `2.4.4-p18/` | `patch/auth/2-4-4-p18-aug-2026.zip` | 7 |

The 2.4.6 and 2.4.7 archives each ship two B2B patch sets, for B2B 1.4.2-p10 and 1.5.2-p5. Apply only
the one matching your `magento/extension-b2b` version. The per-version README explains this.

## Naming

Patches are labelled `os`, `commerce` and `b2b`, for Magento Open Source, Adobe Commerce and the B2B
extension. Adobe's own files use the legacy `-CE` and `-EE` suffixes, and the copies under
`<version>/original/` keep those names unchanged.

The composer package names stay on Adobe's legacy naming, so Open Source is still
`magento/product-community-edition` and Commerce is still `magento/product-enterprise-edition`.

## Layout

Every version folder holds the same four things.

```
<version>/
  README.md               apply instructions for that version
  composer-patches.json   the extra.patches block to merge into composer.json
  patches/                per-package patches, -p1 relative to the package root
  original/               Adobe's unsplit .patch files, for the m2-hotfixes route
```

## What the release fixes

* **B2B** - `Magento\Company\Model\CompanyProfile::filterDataBasedOnCompanyAclPermissions()` changes
  from a denylist to an allowlist. A company user without `edit_account` or `edit_address` could
  previously submit any field outside the hardcoded list and have it saved. A new
  `Magento\Company\Model\CompanyFieldPool` supplies the allowed field names through `di.xml`.
* **Open Source** - the admin WYSIWYG image controllers (`Upload`, `DeleteFiles`, `DeleteFolder`,
  `NewFolder`, `OnInsert`) gain `ADMIN_RESOURCE` constants, so they enforce ACL.
* **Open Source** - `Magento\Customer\Controller\Account\Edit` restricts posted data to the
  attributes the customer form allows, closing a mass assignment hole.
* **Open Source** - `Magento\Review\Controller\Adminhtml\Product\Save`, and Underscore 1.13.6 to
  1.13.8.
* **Commerce** - gift registry view controllers, and the versions-cms hierarchy chooser plus its
  adminhtml template. The versions-cms part only exists in 2.4.7 and newer.

## How these differ from Adobe's originals

Adobe ships one `-p1` diff per product, rooted at the project directory, with paths like
`a/vendor/magento/module-cms/...`. cweagans applies patches inside the package directory, so each
diff was split by target package and its paths rewritten to be package-relative.

Two paths do not survive that transformation and are handled in the per-version README:

* `lib/web/underscore.js` belongs to `magento/magento2-base` and is copied to the project root at
  install time, so the vendor-copy patch may not reach the root copy.
* `vendor/bin/patch-status` is excluded. It is Adobe's patch-status reporting tool, not a security
  fix, and composer owns `vendor/bin/`.

## On Adobe Commerce Cloud, use `original/` instead

Do not use the composer route on Cloud. Copy the unsplit files from `<version>/original/` into
`m2-hotfixes/` at the project root. ece-tools applies them at build time and handles the root files
and `vendor/bin/` correctly.

## Apply this with an AI agent

Give your coding agent shell access to the project, then paste this:

```
Apply the APSB26-92 security patches from <path to this folder> to this Magento project.

1. Read composer.lock. Report the installed version of magento/product-community-edition or
   magento/product-enterprise-edition, and of magento/extension-b2b. Pick the folder in this
   collection that matches. Stop and ask me if none matches.
2. If this project deploys to Adobe Commerce Cloud (a .magento.app.yaml exists), skip the
   composer route. Copy that version's original/ files into m2-hotfixes/ and stop.
3. Otherwise copy that version's patches/ into the project root. Drop any patch for a package
   this project does not have, and drop the B2B variant that does not match extension-b2b.
4. Merge composer-patches.json into composer.json under extra.patches. Keep any patches
   already listed there.
5. Add cweagans/composer-patches if it is absent, and allow the plugin.
6. Dry-run every patch first. Report each result. Do not continue if any one fails.
7. Run composer install, then setup:upgrade, setup:di:compile and cache:flush.
8. Confirm CompanyFieldPool.php exists and CompanyProfile.php uses array_intersect_key.
   Check lib/web/underscore.js at the project root reports VERSION = '1.13.8'.
```

Two rules worth stating to the agent up front. It must never edit files under `vendor/` by hand,
because the next `composer install` wipes them. It must stop and ask rather than force a patch that
does not apply, because a forced patch on a security fix can leave the hole open.
