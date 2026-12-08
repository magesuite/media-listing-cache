# MageSuite_MediaListingCache

## Overview

- Module: `MageSuite_MediaListingCache`
- Namespace: `MageSuite\MediaListingCache`
- Package: `creativestyle/magesuite-media-listing-cache`
- GitLab repo: `magesuite/media-listing-cache`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_Cms`: old WYSIWYG image browser (`Storage`, `Tree` block, `Thumbnail` controller)
  - `Magento_MediaGallery`, `Magento_MediaGalleryUi` (not declared in `module.xml`): new media gallery directory commands, directory tree and listing data provider
- Cache type: `media_listing` (`etc/cache.xml`, `Model/Cache/Type/MediaListing.php`), can be flushed in Cache Management

## Summary

Caches admin listings of the `pub/media` folder, which are slow on large or network-mounted media directories, in its own `media_listing` cache type. It covers the old WYSIWYG image browser (file collection per folder, folder tree JSON) and the new Magento media gallery (directory tree, files grid data per search criteria). Caches are cleaned or patched in place when files are uploaded or deleted and when folders are created or deleted through Magento's APIs; changes made directly on disk show up only after the TTL or a cache flush.

## Features

### 1. Old WYSIWYG image browser cache (HAAR-2666, RK-177)

- Entry: `Plugin/Cms/Model/Wysiwyg/Images/Storage/CacheFilesCollection.php` (around `getFilesCollection`, after `uploadFile`/`deleteFile`/`createDirectory`/`deleteDirectory`), `Plugin/Cms/Block/Adminhtml/Wysiwyg/Images/Tree/CacheTreeJson.php` (around `getTreeJson`), `Plugin/Cms/Controller/Adminhtml/Wysiwyg/Images/Thumbnail.php` (after `execute`); all `etc/adminhtml/di.xml`, sortOrder 10
- Logic:
  - files collection: key `md5(path . type)`, tag `files_collection`, TTL 1 day; items stored as JSON per item and rebuilt into a plain `\Magento\Framework\Data\Collection` of `DataObject`s (not the original collection class)
  - tree JSON: key `tree_json_<md5(node param)>`, tag `tree_json`, TTL 1 day; cleaned on directory create/delete only
  - upload/delete of a file and the thumbnail controller dispatch the event `media_gallery_upload`, which `Observer/CleanCacheAfterFileUpload.php` (global `etc/events.xml`) handles by cleaning tags `files_collection` and `MEDIA_LISTING_CACHE`
- Gotchas:
  - the thumbnail controller is hit only for files without a generated thumbnail; cleaning the listing there is intentional, so the next listing gets the direct thumbnail URL
  - `media_gallery_upload` is also dispatched by `magesuite-image-editor` (`Model/ImageUploader.php`) after a cropped image is saved

### 2. New media gallery cache (TOYS-670, RK-727, RK-2105)

- Why: the new media gallery was too slow on large media folders; RK-2105 asked that the directory tree is not lost on folder changes
- Entry:
  - `Plugin/MediaGalleryUi/Model/Directories/GetDirectoryTree/CacheDirectoryTree.php`, around `execute`, `etc/adminhtml/di.xml`, sortOrder 100
  - `Plugin/MediaGalleryUi/Model/Listing/DataProvider/CacheFilesListing.php`, around `getData`, `etc/adminhtml/di.xml`, sortOrder 10
  - `Plugin/MediaGallery/Model/Directory/Command/CreateByPaths/UpdateDirectoryTreeCache.php` and `.../DeleteByPaths/UpdateDirectoryTreeCache.php`, after `execute`, global `etc/di.xml`, sortOrder 10
- Logic:
  - directory tree: one entry `new_media_gallery_directory_tree`, tag `DIRECTORY_TREE_CACHE`, TTL 14 days
  - on folder create/delete the cached tree is patched in place (node added under its parent path / removed), not flushed; with no cached tree it is first built through `GetDirectoryTree`
  - files grid: key from `Model/Cache/CacheKeyGenerator.php` (md5 of request name, page, page size, filters per group, sort orders), tag `MEDIA_LISTING_CACHE`, TTL 1 day; cleaned on every `media_gallery_upload` event
- Gotchas:
  - `CacheDirectoryTree::aroundExecute()` ignores the `$path` and `$loadWholeTree` arguments that `GetDirectoryTree::execute()` has on Magento 2.4.9 (lazy tree mode, `directoryTree.js` sends `loadWholeTree=0`): it always returns and caches the whole tree, so lazy loads of a sub-path get the full tree
  - with no cached tree, `addDirectoryToTreeCache()` builds the tree from disk after the folder was already created and then appends it again, so the new folder can appear twice until the cache is flushed
  - `removeDirectoryFromParent()` uses `unset()` without reindexing, so children arrays can get gaps and be sent to jstree as JSON objects
  - files added outside Magento (deploy, rsync, `media-gallery:sync`) are not seen until the TTL ends or the cache type is flushed

## Known inaccuracies

- `etc/module.xml` sequences only `Magento_Cms`; `Magento_MediaGallery` and `Magento_MediaGalleryUi` are used (plugins, cache type constructor) but not declared
- `README.md` only links to a Confluence page

## Tests

- `Test/Integration/Model/Cache/CacheKeyGeneratorTest.php`: cache keys differ for filter layout and pagination (hard-coded md5 values)
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-media-listing-cache/Test/Integration/` (run as in `mgs-cli`)
- Not covered: all plugins, tree patching, cache cleaning
