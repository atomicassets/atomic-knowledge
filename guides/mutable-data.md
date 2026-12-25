---
scope: Keeping game state such as level, XP, or skin in asset mutable data - updates, attribute types, image changes, API filters, and AtomicHub market filters
depends-on:
    - reference/atomicassets/actions.md
    - reference/atomicassets/data-precedence.md
    - reference/atomicassets/custom-types.md
    - reference/numeric-values-in-json.md
    - reference/media.md
key-modules:
    - "atomicassets-contract (v2.0.0): src/atomicassets.cpp"
    - "atomicassets-api (2.2.0): src/api/namespaces/atomicassets/utils.ts; live reads of wax.api.atomicassets.io, resizer.atomichub.io, and the atomhubtools contract on WAX mainnet"
---

# Keep game state in mutable data

A game can store values that change, such as a level, XP, or a skin, in the mutable data of an asset. This guide covers how to update those values, which attribute types to give them, and how players can search by them.

The examples read `whatifvalley`, a WAX mainnet collection that keeps the artwork and class of a hero on the template and its level and XP in mutable data. The level and XP change as the game runs, and a later read can return other numbers.

## Send every attribute on each update

`setassetdata` replaces the whole mutable map of the asset. It does not merge the new values into the old ones, and an attribute left out of `new_mutable_data` is gone after the action. To change one attribute, read the current mutable data, change that attribute, and send the full map. Two services that update the same asset at the same time can overwrite each other, because each one sends the map it read.

The action has no limit on how often an asset can change. Each update is a transaction that uses CPU and NET. Save the result of a match or a session instead of every step inside it.

The `authorized_editor` must be on the collection's list of authorized accounts. That account also becomes the RAM payer of the asset row, even when another account paid for the mint. Give it enough RAM for the assets it will edit.

Source: `atomicassets-contract` v2.0.0 `src/atomicassets.cpp:799-839` (`setassetdata`: authorization check, `serialize(new_mutable_data, ...)` assigned over the old bytes, `ram_payer` set to `authorized_editor`, no time check)

## Keep a changing attribute out of the other layers

The same attribute name can exist on the template, in the asset's immutable data, and in its mutable data. The hosted API merges these layers into one `data` object, and the template's immutable value wins, then the asset's immutable value, then the asset's mutable value. An `img` on the template therefore hides an `img` in mutable data.

Before you create the template, decide which attributes will change. If the image has to change with the level or skin, leave `img` out of both the template and the immutable data, and set it in mutable data on every asset. Neither immutable layer can be edited later.

Source: [Attribute data precedence](../reference/atomicassets/data-precedence.md#effective-attribute-precedence) ("Effective attribute precedence"), which cites the contract and the reader; live `GET https://wax.api.atomicassets.io/atomicassets/v1/assets/1100005526272` (`img` and `class` come from the template, `level` and `xp` from `mutable_data`)

## Give a new image a new reference

When the image changes, upload the new file to IPFS and write its new CID to `img`. A new file always has a new CID, because a CID identifies one exact file.

Do not replace a file behind an `https://` URL that stays the same. AtomicHub shows images through a resizer, and the resizer returns each successful image response with `cache-control: public, max-age=2678400`, which lets a browser keep its copy for 31 days. The image reference is part of the resizer URL, so a new reference is a new URL and does not reuse the old copy.

Source: live `HEAD https://resizer.atomichub.io/images/v1/preview?ipfs=QmW785H91KGXrgA4tp2tZDtc6HXXKEepNncKkdoo3sZGet&size=370` (HTTP 200, `cache-control: public, max-age=2678400`); [Media conventions](../reference/media.md#media-values-are-bare-ipfs-references-in-several-shapes) ("Media values are bare IPFS references, in several shapes") for the value forms

## Choose attribute types

For a number, use the smallest integer type that fits:

| Value | Type | Largest value |
| --- | --- | --- |
| Level, tier | `uint8` | 255 |
| Attack, health, speed | `uint16` | 65,535 |
| XP, score | `uint32` | 4,294,967,295 |
| Skin, class, rank | `string` | |

Use `uint64` only for a number that does not fit in `uint32`. The hosted API returns `uint8`, `uint16`, and `uint32` values as JSON numbers and `uint64` values as strings, and a filter has to use the matching type. A schema can gain attributes, but the type of an existing attribute cannot change.

Source: [AtomicAssets attribute type system](../reference/atomicassets/custom-types.md#allowed-format-type-strings) ("Allowed format type strings"); [Numeric values in JSON](../reference/numeric-values-in-json.md#a-hosted-apis-type-follows-the-path-the-value-took-in) ("A hosted API's type follows the path the value took in"); live reads of `/atomicassets/v1/assets/1100005526272` (`level` declared `uint8`, returned as `15`) and `/atomicassets/v1/assets/1100005594756` (`level` declared `uint64`, returned as `"1"`)

## Filter by a mutable attribute through the API

Use the `mutable_data` prefix with the type of the value. This request returns assets whose mutable `level` is the number 15:

```sh
curl 'https://wax.api.atomicassets.io/atomicassets/v1/assets?collection_name=whatifvalley&schema_name=heroes&mutable_data:number.level=15&limit=1'
```

The table compares that filter with other prefixes and types:

| Filter | Result |
| --- | --- |
| `mutable_data:number.level=15` | matches |
| `mutable_data:text.level=15` | empty, because the stored value is a number |
| `mutable_data.level=15` | empty, because a filter with no type compares text |
| `data:number.level=15` | empty, because `data` reads template data on this route |

For a `uint64` level the types swap: `mutable_data:text.level=1` matches and `mutable_data:number.level=1` does not. A filter that finds nothing still answers HTTP 200 with an empty list, the same response as for a level that no player has reached.

These filters match exact values and do not accept a range. To let players search "level 10 to 19", store a second mutable string attribute such as `level_band` with the value `10-19`, and update it with the level. A market filter on `level_band` also gives players a shorter list.

Source: `atomicassets-api` 2.2.0 `src/api/namespaces/atomicassets/utils.ts:38-107` (`buildDataConditions`: typed prefixes, `data` applied to the template, `@>` containment on `mutable_data`); live `GET https://wax.api.atomicassets.io/atomicassets/v1/assets` with each filter above, on `whatifvalley` `heroes` and, for `uint64`, on `pxawuniverse` `account`

## Add the attribute to the AtomicHub market filters

By default, AtomicHub builds the filters of a collection from template data. To add a filter on a mutable attribute, open the Market Filter Editor at `https://atomichub.io/tools/editor/filters/wax-mainnet/<collection_name>` and sign in with an authorized account of the collection.

1. Select the schema.
2. Select **Add Filter**.
3. Select the data type **`Mutable NFT Data`**, then the attribute.
4. Enter a position, a filter name, and each value that players can choose.
5. Submit the form.
6. Select **Save Changes**.
7. Sign the transaction.

AtomicHub does not generate the values for mutable data. When the game adds a value, add it to the filter.

The first custom filter on a schema replaces all of its default filters. If players still need rarity or another default filter, add it again as a custom filter. The **Default** tab holds your collection-wide filters, not the built-in ones. They apply when a visitor has selected no schema, and to every schema that has no custom filters of its own.

Source: live `get_abi` of `atomhubtools` on WAX mainnet (`https://wax.greymass.com`) (`setcolfilter` with `schema_name`, `attribute_name`, `data_type`, `possible_values`, `position`, and `order`) and live `get_table_rows` of its `colfilters` table (scope `215yuedonghy` holds a row with `data_type` `mutable` and an empty `schema_name`, the form the **Default** tab writes); the editor steps and the replacement rule are read from the AtomicHub frontend, whose source is not public
