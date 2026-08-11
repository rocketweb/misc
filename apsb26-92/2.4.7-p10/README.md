# APSB26-92 composer patches - Magento 2.4.7-p10

Adobe August 2026 security release, repackaged from the `2.4.7-p10` isolated patch files into
per-package patches for [cweagans/composer-patches](https://github.com/cweagans/composer-patches).

Source archive: `_src/2.4.7-p10.zip` from `repo.magento.com`.

## Contents

| Patch file | Package | Product |
|---|---|---|
| `magento-magento2-base--apsb26-92-os-247p10.patch` | `magento/magento2-base` | Open Source |
| `magento-module-cms--apsb26-92-os-247p10.patch` | `magento/module-cms` | Open Source |
| `magento-module-company--apsb26-92-b2b-142p10.patch` | `magento/module-company` | B2B |
| `magento-module-company--apsb26-92-b2b-152p5.patch` | `magento/module-company` | B2B |
| `magento-module-company-graph-ql--apsb26-92-b2b-142p10.patch` | `magento/module-company-graph-ql` | B2B |
| `magento-module-company-graph-ql--apsb26-92-b2b-152p5.patch` | `magento/module-company-graph-ql` | B2B |
| `magento-module-customer--apsb26-92-os-247p10.patch` | `magento/module-customer` | Open Source |
| `magento-module-gift-registry--apsb26-92-commerce-247p10.patch` | `magento/module-gift-registry` | Commerce |
| `magento-module-review--apsb26-92-os-247p10.patch` | `magento/module-review` | Open Source |
| `magento-module-versions-cms--apsb26-92-commerce-247p10.patch` | `magento/module-versions-cms` | Commerce |

Adobe names its own files `-CE` and `-EE`. Those are the legacy names for Open Source and Commerce.
The files under `original/` keep Adobe's naming. The composer patches use `os` and `commerce`.

## Pick one B2B variant

This release ships two B2B patch sets. Keep only the one that matches your installed `magento/extension-b2b` version. Remove the other from `composer.json` and from `patches/`.

* `142p10` targets `magento/extension-b2b` **1.4.2-p10**
* `152p5` targets `magento/extension-b2b` **1.5.2-p5**

Check yours:

```bash
composer show magento/extension-b2b | head -3
```

## Install

1. Copy the `patches/` directory into your project root.

2. Require the patch plugin, if the project does not have it:

```bash
composer require cweagans/composer-patches
```

3. Merge `composer-patches.json` into your `composer.json`. The `extra.patches` block:

```json
{
    "extra": {
        "patches": {
            "magento/magento2-base": {
                "APSB26-92 August 2026 security release (os-247p10) for Magento 2.4.7-p10": "patches/magento-magento2-base--apsb26-92-os-247p10.patch"
            },
            "magento/module-cms": {
                "APSB26-92 August 2026 security release (os-247p10) for Magento 2.4.7-p10": "patches/magento-module-cms--apsb26-92-os-247p10.patch"
            },
            "magento/module-company": {
                "APSB26-92 August 2026 security release (b2b-142p10) for Magento 2.4.7-p10": "patches/magento-module-company--apsb26-92-b2b-142p10.patch",
                "APSB26-92 August 2026 security release (b2b-152p5) for Magento 2.4.7-p10": "patches/magento-module-company--apsb26-92-b2b-152p5.patch"
            },
            "magento/module-company-graph-ql": {
                "APSB26-92 August 2026 security release (b2b-142p10) for Magento 2.4.7-p10": "patches/magento-module-company-graph-ql--apsb26-92-b2b-142p10.patch",
                "APSB26-92 August 2026 security release (b2b-152p5) for Magento 2.4.7-p10": "patches/magento-module-company-graph-ql--apsb26-92-b2b-152p5.patch"
            },
            "magento/module-customer": {
                "APSB26-92 August 2026 security release (os-247p10) for Magento 2.4.7-p10": "patches/magento-module-customer--apsb26-92-os-247p10.patch"
            },
            "magento/module-gift-registry": {
                "APSB26-92 August 2026 security release (commerce-247p10) for Magento 2.4.7-p10": "patches/magento-module-gift-registry--apsb26-92-commerce-247p10.patch"
            },
            "magento/module-review": {
                "APSB26-92 August 2026 security release (os-247p10) for Magento 2.4.7-p10": "patches/magento-module-review--apsb26-92-os-247p10.patch"
            },
            "magento/module-versions-cms": {
                "APSB26-92 August 2026 security release (commerce-247p10) for Magento 2.4.7-p10": "patches/magento-module-versions-cms--apsb26-92-commerce-247p10.patch"
            }
        }
    }
}
```

4. Allow the plugin and apply:

```bash
composer config --no-plugins allow-plugins.cweagans/composer-patches true
composer install
```

To force a re-apply after editing a patch, remove the package and reinstall:

```bash
rm -rf vendor/magento/module-company && composer install
```

## Verify

Each patch must apply with no rejects. Check one by hand:

```bash
patch -p1 --dry-run -d vendor/magento/module-company -i patches/<file>.patch
```

Then confirm the B2B fix landed:

```bash
grep -n "array_intersect_key" vendor/magento/module-company/Model/CompanyProfile.php
ls vendor/magento/module-company/Model/CompanyFieldPool.php
```

Rebuild after any patch run:

```bash
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento cache:flush
```

## Two things the composer route does not cover

**`lib/web/underscore.js`.** The patch bumps Underscore from 1.13.6 to 1.13.8, which hardens the
`DataView` checks against an overridden native `DataView`. The file belongs to
`magento/magento2-base`, which composer installs to `vendor/magento/magento2-base/` and then copies
into the project root. The patch here targets the vendor copy. Whether the root copy picks the change
up depends on install order, so check both:

```bash
grep -c "VERSION = '1.13.8'" lib/web/underscore.js vendor/magento/magento2-base/lib/web/underscore.js
```

If the root copy is unpatched, cut the single hunk out of the unsplit Adobe patch and apply it from
the project root:

```bash
awk '/^diff --git a\/lib\/web\/underscore.js/{f=1} /^diff --git a\/vendor/{f=0} f' \
  original/247p10-2026-08-001-CE.patch > /tmp/underscore.patch
patch -p1 -i /tmp/underscore.patch
```

**`vendor/bin/patch-status`.** The original archive rewrites this file. It is Adobe's patch-status
reporting tool, not a security fix, and composer owns `vendor/bin/`, so it is left out here. Nothing
breaks. `bin/patch-status` just keeps reporting the pre-patch state.

## Adobe Commerce Cloud

Do not use this composer route on Cloud. Put the original unsplit `.patch` files from
`original/` into `m2-hotfixes/` in the project root. ece-tools applies everything there at
build time, in alphabetical order, and it handles the root files and `vendor/bin/` correctly.

## Apply this with an AI agent

Give your coding agent shell access to the project, then paste this:

```
Apply the APSB26-92 security patches from <path to this folder> to this Magento project.

1. Read composer.lock. Report the installed version of magento/product-community-edition or
   magento/product-enterprise-edition, and of magento/extension-b2b. Stop and ask me if the
   Magento version does not match 2.4.7-p10.
2. If this project deploys to Adobe Commerce Cloud (a .magento.app.yaml exists), skip the
   composer route. Copy the files from original/ into m2-hotfixes/ and stop.
3. Otherwise copy patches/ into the project root. Drop any patch for a package this project
   does not have, and drop the B2B variant that does not match the installed extension-b2b.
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
