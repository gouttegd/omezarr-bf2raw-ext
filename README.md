OME-Zarr “Bioformats2Raw” extension
===================================

This repository describes an extension for the
[OME-Zarr image file format](https://ngff.openmicroscopy.org).

The extension is built on top of the extensibility mechanism proposed by
[RFC 8](https://ngff.openmicroscopy.org/rfc/8/index.html).

## Background: The bioformats2raw layout

The [bioformats2raw](https://github.com/glencoesoftware/bioformats2raw) tool
allows to convert an image file (in any format supported by the Bioformats
library) into a OME-Zarr fileset.

OME-Zarr filesets produced by this tool follow a
[conventional layout](https://ngff.openmicroscopy.org/specifications/0.6/index.html#bioformats2raw-layout-metadata-transitional)
where:

- the OME metadata that, for the time being, cannot be represented in OME-Zarr’s
  JSON metadata are stored in a OME-XML file that is always found under
  `OME/METADATA.ome.xml`;
- individual images are stored in consecutively numbered Zarr groups, starting
  from `0` and in the same order as the order of the `Image` elements in the
  OME-XML file.

This conventional layout allows implementation to always know where to find the
OME metadata for a given image in such a OME-Zarr fileset. For example, to get
the metadata corresponding to the image in Zarr group `1`, find the second
`Image` element in the `OME/METADATA.ome.xml` file.

The OME-Zarr specification states that “an upcoming NGFF specification will
replace this layout with explicit metadata.” The extension proposed here is an
attempt to do precisely that.

That is, the extension allows the creator of an OME-Zarr fileset to explicitly
declare, for any given image within the fileset, (1) where to find the OME-XML
file containing the original OME metadata (instead of having to rely on
hardcoded knowledge about the `OME/METADATA.ome.xml` path), and (2) what is the
ID of the corresponding `Image` element in that OME-XML file (instead of having
to rely on the order of both `Image` elements and Zarr groups).

## Extension metadata

**Extension ID**

The extension currently has the ID `https://ome.incenp.org/bioformats2raw/v1`.

> Of note, that ID may change in the future. It has been minted in my own
> namespace (`incenp.org`), but we _may_ want to use a namespace that is more
> closely related to OME-Zarr.

**Human-readable name**

Bioformats2Raw

**Human-readable description**

Explicit metadata for the transitional Bioformats2Raw layout.

**Versioning**

Current version is `1.0`. No breaking changes are ever expected in any future
`1.x` version.

**Homepage**

`https://incenp.org/dvlpt/ome/omezarr-bf2raw/`

**Schemas**

LinkML: `https://incenp.org/dvlpt/ome/omezarr-bf2raw/bf2raw.yaml`

**Important?**

No.

## Custom types

The extension provides two custom types of trait, which are intended to work
together.

### The `metadata_store` trait

This trait MUST be carried by the _OME-Zarr envelope_ object. It is intended to
provide paths to OME-XML metadata files, where each path is given an ID that can
be referenced from the other type of trait (described in the next section).

> We explicitly provision for _several_ OME-XML files, as an intended
> improvement over the conventional (hardcoded) `bioformats2raw` layout which
> only allowed one OME-XML file – and thereby prevented creating OME-Zarr
> filesets that could contain an assembly of several original OME files.

The `metadata_store` trait has only one field named `xml_files`, whose value
MUST be a dictionary where

- the key is a unique ID;
- the value is the path to a OME-XML metadata file, relatively to the current
  `zarr.json` file whose OME-Zarr envelope is carrying the trait.

### The `metadata_link` trait

This trait SHOULD be carried by a `multiscale` node. It MAY also be carried by
another type of node that represents some image, should such types be later
defined (either in a future revision of the specification or by a third-party
extension). It is intended to provide the link between the image represented by
the node and the `Image` XML element.

The `metadata_link` trait has two fields, both required:

- `metadata_file` is the ID of the OME-XML metadata file containing the metadata
  for the image represented by the current node; it MUST correspond to a key in
  the `xml_files` dictionary in the `metadata_store` trait carried by the
  OME-Zarr envelope in the same `zarr.json` document;
- `image_id` is the ID of the `Image` element describing the image represented
  by the current node, in the OME-XML metadata file referenced by the previous
  field.

## Example

This is the top-level `zarr.json` file of an OME-Zarr fileset that contains two
multiscale images following the conventional `bioformats2raw` layout (OME-XML
file located in `OME/METADATA.ome.xml`, first image in group `0`, second image
in group `1`), with the explicit metadata added by the proposed extension:

```jsonc
{
  "zarr_format": 3,
  "node_type": "group",
  "attributes": {
    "ome": {
      "version": "1.0a1",
      "extension_manifest": [
        {
          // The declaration of the extension
          "id": "https://ome.incenp.org/bioformats2raw/v1",
          "version": "1.0",
          "name": "Bioformats2Raw",
          "description": "Explicit metadata for the transitional Bioformats2Raw layout.",
          "homepage": "https://incenp.org/dvlpt/ome/omezarr-bf2raw/",
          "schemas": [
            {
              "type": "LinkML",
              "url": "https://incenp.org/dvlpt/ome/omezarr-bf2raw/bf2raw.yaml",
            },
          ],
        },
      ],
      "traits": [
        {
          // The "metadata_store" trait
          "type": "https://ome.incenp.org/bioformats2raw/v1#metadata_store",
          "xml_files": {
            // Location of the OME-XML files (only one file in this case)
            "ome_metadata0001": "OME/METADATA.ome.xml",
          },
        },
      ],
      "content": {
        // The top-level collection containing all multiscale nodes
        "type": "collection",
        "id": "col0001",
        "nodes": [
          {
            // The first image, located in Zarr group "0"
            "type": "multiscale",
            "id": "multiscale0001",
            "ref": { "steps": [{ "type": "zarr", "path": "./0" }] },
            "traits": [
              {
                // The "metadata_link" trait
                "type": "https://ome.incenp.org/bioformats2raw/v1#metadata_link",
                // OME-XML metadata are in the OME-XML file with ID "ome_metadata0001"
                "metadata_file": "ome_metadata_0001",
                // Corresponding Image element in that OME-XML file has ID "Image:0"
                "image_id": "Image:0",
              },
            ],
          },
          {
            // The second image, located in Zarr group "1"
            "type": "multiscale",
            "id": "multiscale0002",
            "ref": { "steps": [{ "type": "zarr", "path": "./1" }] },
            "traits": [
              {
                // The "metadata_link" trait
                "type": "https://ome.incenp.org/bioformats2raw/v1#metadata_link",
                // OME-XML metadata are in the OME-XML file with ID "ome_metadata0001"
                "metadata_file": "ome_metadata0001",
                // Corresponding Image element in that OME-XML file has ID "Image:1"
                "image_id": "Image:1",
              },
            ],
          },
        ],
      },
    },
  },
}
```

This assumes the `OME/METADATA.ome.xml` file contains, at a minimum, something
like this:

```xml
<OME xmlns="http://www.openmicroscopy.org/Schemas/OME/2016-06"
     xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.openmicroscopy.org/Schemas/OME/2016-06 http://www.openmicroscopy.org/Schemas/OME/2016-06/ome.xsd">
  <Image ID="Image:0" Name="alice">
    <Pixels ID="Pixels:0" DimensionOrder="XYZCT" Type="uint16" SizeX="2080" SizeY="1552" SizeZ="1" SizeC="5" SizeT="1">
      <MetadataOnly/>
    </Pixels>
  </Image>
  <Image ID="Image:1" Name="bob">
    <Pixels ID="Pixels:1" DimensionOrder="XYZCT" Type="uint16" SizeX="2080" SizeY="1552" SizeZ="1" SizeC="5" SizeT="1">
      <MetadataOnly/>
    </Pixels>
  </Image>
```
