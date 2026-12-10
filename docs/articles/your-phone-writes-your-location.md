---
title: "Your phone writes your location into every photo"
meta_description: "How Cloomba removes GPS coordinates from the EXIF data of uploaded photos without changing a single pixel."
section: "Build notes"
section_position: 10
position: 10
status: published
generated: from whitetown/cloomba-content — do not edit here, open an issue instead
---

I knew photos could contain more information than what you see in them. [EXIF](https://en.wikipedia.org/wiki/Exif) metadata can reveal which camera took a picture, when it was taken, and sometimes even the exact location.

I also knew something else: the first photos uploaded to Cloomba came from me and our earliest supporters. We stored them as originals. No resizing, no compression, no changes.

That made me curious. Were we keeping more information than we should?

I checked.

We were.

### What was exposed, and what wasn't

The good news was that the photos people actually see on Cloomba were already safe.

Whether you browse on the web or in our apps, every photo goes through an image resizer. It creates a smaller version and strips the metadata along the way. So when someone views photos from an event, they never receive the original GPS coordinates.

But the originals were another matter.

They live in storage, which has a public address. Our own design document explicitly said that originals were "never served raw".

That turned out not to be true. Anyone who knew the address of a file could download it exactly as it had been uploaded, including all its metadata.

In November 2026, I checked a sample of 42 photos. Six contained actual GPS coordinates.

All six were taken with an iPhone and uploaded through our iOS app, which sends photos without modifying them. The web uploads were mostly unaffected, but for a different reason: the web app re-encodes large photos before uploading, and that process removes the EXIF metadata.

So we had a gap. It wasn't visible when browsing photos, but the original files were telling a different story.

### Two ways to fix it

There were two obvious approaches.

We could hide the original files behind another layer of infrastructure, making sure nobody could access them directly.

Or we could remove the sensitive location data from the files themselves.

We chose the second option.

It is done once, and it does not depend on infrastructure. Hiding a file works only as long as every layer in front of it keeps doing its job. Removing the location data means the information simply isn't there anymore, regardless of where the file ends up.

### Fixing the photos without moving them

There was one important constraint: photos should never have to pass through our API server.

Uploading a photo to the server just to process it and send it back would mean extra CPU, memory and network traffic. It would also introduce another dependency into a process that doesn't need one.

The files were already in the right place. We just needed to process them there.

Cloomba uses [Cloudflare R2](https://www.cloudflare.com/products/r2/) for storage, and R2 can notify us whenever a new file arrives. That gave us a simple way to handle the problem without changing the upload flow.

A small Cloudflare Worker does the rest:

1. A photo arrives in storage, and R2 sends a message to a queue.
2. The Worker reads the first 64 KB of the file, where the EXIF block normally lives. If that is not enough, it reads the whole file.
3. If there's no GPS information, it stops. That's the case for most photos.
4. If GPS coordinates are present, it overwrites those bytes with zeros, directly in the stored file.
5. It then verifies the result: no GPS coordinates remain in the EXIF block, the file has exactly the same length, and nothing outside the GPS block has changed.

And this is the important part: **we don't re-encode the picture.**

Not a single pixel changes. The orientation, camera information and other metadata remain intact. The file stays exactly the same size, which means no database updates, no changes to the apps, and no compatibility issues with older app versions.

They all continue reading the same file from the same address.

There is one small window: a newly uploaded photo can still contain its location for a few seconds, until the Worker processes it.

### What about the photos already uploaded?

Fixing new uploads was only half the job. We also had to deal with everything already sitting in storage.

I started with a dry run. It scanned every file without changing anything, simply counting how many still contained GPS coordinates.

The result: 1,038 files checked, 87 containing GPS data.

All 87 were JPEGs.

Before running the actual cleanup, I wanted to look at those photos, to refresh my memory of where they had been taken.

Most were from meetups, coworking spaces and similar places. Nothing pointed to someone's home address.

Then I ran the cleanup.

And afterwards, I ran the dry run again.

This time, it found zero files with GPS coordinates.
