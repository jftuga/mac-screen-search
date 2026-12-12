# Testing photo orientation

[← Repository home](https://github.com/jftuga/mac-screen-search)

**Quick links:** [Take photos](#1-take-the-photos) | [Transfer](#2-transfer-the-originals) | [Check tags](#3-confirm-the-orientation-tags) | [Build](#4-build-both-versions) | [Test](#5-run-the-tests) | [Expected results](#expected-results)

These steps check that `-f` mode saves phone photos upright. Phones usually store pixels as the sensor captured them and add an EXIF `Orientation` tag that tells viewers how to rotate them. Version 1.8.0 and earlier saved those pixels without the tag, so a matched photo could end up sideways or upside down. Version 1.8.1 rotates the pixels upright when it loads the image.

`-f` mode overwrites files in place, so only run these steps on copies. Requires `exiftool` (`brew install exiftool`).

## 1. Take the photos

Print or display a page with large, clear text that includes the word `invoice`. Prop the page upright rather than laying it flat, because a phone pointed straight down may guess its orientation wrong.

Using the rear camera, take one photo in each position:

| Phone position | Typical tag |
|---|---|
| Portrait | `Rotate 90 CW` |
| Landscape | `Horizontal (normal)` or `Rotate 180` |
| Landscape, turned the other way | the other of those two |
| Portrait, upside down | `Rotate 270 CW` |

Tags vary by phone. You need at least one photo tagged with something other than `Horizontal (normal)`; an ordinary portrait photo is usually enough. Also take one photo of something without the word `invoice`.

Do not crop or edit the photos. Editing can save the photo already upright, which removes the tag being tested.

## 2. Transfer the originals

Use a method that does not convert the files:

- AirDrop, with **All Photos Data** turned on under **Options** in the share sheet (iPhone)
- A USB cable and the Image Capture app (iPhone)
- A USB cable and a file transfer app (Android)

Avoid messaging apps, email, and social media. They often resize photos or remove the tag.

Put the photos in `~/orientation-test/originals`, and make working copies:

```sh
mkdir -p ~/orientation-test/originals
# move the transferred photos into ~/orientation-test/originals, then:
cd ~/orientation-test
cp -Rp originals old
cp -Rp originals new
```

## 3. Confirm the orientation tags

```sh
exiftool -T -FileName -Orientation -ImageSize originals
```

If every photo shows `Horizontal (normal)` or `-`, the transfer removed the tags or the phone did not write them. The test proves nothing until at least one photo shows a rotation.

## 4. Build both versions

From the repository directory:

```sh
make
cp -f mac-screen-search ~/orientation-test/mss-new
git show v1.8.0:mac-screen-search.swift > ~/orientation-test/v1.8.0.swift
swiftc -O -o ~/orientation-test/mss-old ~/orientation-test/v1.8.0.swift
```

Check that they report `v1.8.1` and `v1.8.0`:

```sh
cd ~/orientation-test
./mss-new -v
./mss-old -v
```

## 5. Run the tests

Quote the glob patterns. They are case-sensitive, and phones often use uppercase extensions such as `.HEIC`.

**List matches.** This does not change any files:

```sh
./mss-new -l "invoice" -f 'new/*'
```

**Outline matches** with the old and new versions, then compare them in Preview:

```sh
./mss-old "invoice" -f 'old/*'
./mss-new "invoice" -f 'new/*'
open -a Preview old/*
open -a Preview new/*
```

**Redact matches** on a fresh set of copies:

```sh
cp -Rp originals redacted
./mss-new -r -c black "invoice" -f 'redacted/*'
open -a Preview redacted/*
```

**Check the tags and sizes** after the change:

```sh
exiftool -T -FileName -Orientation -ImageSize new
```

**Check that the photo without a match was not changed:**

```sh
shasum originals/* new/* | sort
```

Its checksum should appear twice, once for each directory.

## Expected results

| Check | v1.8.0 (`old`) | v1.8.1 (`new`) |
|---|---|---|
| Rotated photo with a match | Displays sideways or upside down | Displays upright |
| Photo tagged `Horizontal (normal)` | Displays upright | Displays upright |
| Orientation tag on files with a match | Removed | Removed |
| Image size, `Rotate 90 CW` or `Rotate 270 CW` | Unchanged | Width and height swapped |
| Boxes and redactions | Cover the text | Cover the text |
| Photo without a match | Unchanged | Unchanged |

These are not failures of the orientation fix:

- Location, camera model, and other metadata are removed from files with a match
- Vivid colors can look slightly muted, because wide-color (Display P3) photos are saved as sRGB
- v1.8.0 cannot save `.heif` files (`Failed to create image destination`) and leaves them unchanged; v1.8.1 can. Google Photos downloads often use this extension
- OCR can miss text that is blurry, small, or at an angle. Try `-e` or `-d 1`

If a photo fails, keep its original and record the output of this command:

```sh
exiftool -G1 -s -FileType -Orientation -ImageSize -Make -Model originals/<file>
```

## Clean up

Move `~/orientation-test` to the Trash when finished.
