

This discussion applies to the case where the mp4 file is self-contained, and has an 'mdat' box containing the media data and a 'moov' box containing the metadata that references the media data. 

![./images/iso_file.png](./images/iso_file.png)

(diagram from ISO/IEC 14496-12 – MPEG-4 Part 12)

Annex A. of ISO/IEC 14496-12 – MPEG-4 Part 12 contains a description of how the media data is laid out within the  file as an interleaved set of samples and how the sample table box container (stbl) contains a set of tables that are used to identify the position of individual samples within the file.

The text of the standard document is perfectly well written, but it greatly helps to understand the relationship between the different tables (stco, stsz, stsc etc.) through a worked example. Hence why I've written this page. 

First of all some definitions from the standard:
* **chunk:**
contiguous set of samples for one track
* **sample:**
all the data associated with a single timestamp

It is quite possible (and quite common) that a chunk only contains one sample, but it seems to be usual for a chunk to contain n-samples where n is a single or double-digit number.

The data for the example comes from a real file that has two tracks (track 1 is a audio track, track 2 is video track) and an mdat section located at 121915 bytes from the start of the file. 

Each track has an stbl container and hence it's own set of sample tables.  

### stco: chunk offset box
Gives a byte offset for each chunk _from the start of the file_.

for **track 1** the start of the table looks like this:
```
Has header:
{"size": 1312, "type": "stco"}

Has values:
{
    "version": 0,
    "flags": "0x000000",
    "entry_count": 324,
    "entry_list": [
        { "chunk_offset": 121923 } ,
        { "chunk_offset": 897412 } ,
        { "chunk_offset": 1170432 } ,
        { "chunk_offset": 1426814 } ,
```

and for **track 2** the start of the table looks like this:

```
Has header:
{"size": 1224, "type": "stco"}

Has values:
{
    "version": 0,
    "flags": "0x000000",
    "entry_count": 302,
    "entry_list": [
        { "chunk_offset": 130635 },
        { "chunk_offset": 904603 },
        { "chunk_offset": 1177851 },
        { "chunk_offset": 1434346 },
```

So the first chunk of track 1 (byte offset 121923) starts immediately after the 8 bytes of the mdat header (this is not always the case, sometimes there appears to be some kind of pre-amble at the start of the mdat before the referenced chunks) and is followed by the first chunk of track 2 which in turn is followed by the second chunk of track 1 and so on. 


### stsc: sample to chunk box
This table is used to work out how many samples a a given chunk contains. 


for **track 1** the table looks like this:

```
Has header:
{"size": 52, "type": "stsc"}


Has values:
{     "version": 0,
    "flags": "0x000000",
    "entry_count": 3,
    "entry_list": [
        { "first_chunk": 1,
            "samples_per_chunk": 12,
            "samples_description_index": 1 } ,
        { "first_chunk": 2,
            "samples_per_chunk": 11,
            "samples_description_index": 1 } ,
        { "first_chunk": 324,
            "samples_per_chunk": 5,
            "samples_description_index": 1 } 
    ]
}
```

and for **track 2** the start of the table looks like this:

```
Has header:
{"size": 1180, "type": "stsc"}

Has values:
{
    "version": 0,
    "flags": "0x000000",
    "entry_count": 97,
    "entry_list": [
        { "first_chunk": 1,
            "samples_per_chunk": 31,
            "samples_description_index": 1 },
        { "first_chunk": 2,
            "samples_per_chunk": 30,
            "samples_description_index": 1 },
        { "first_chunk": 17,
            "samples_per_chunk": 29,
            "samples_description_index": 1 },
        { "first_chunk": 18,
            "samples_per_chunk": 28,
            "samples_description_index": 1 },
```

From this we ascertain that **track 1/chunk 1** contains 12 contiguous samples, **track 1/chunk 2** contains 11 samples and all other **track 1** chunks will contain 5 samples each. 

For **track 2**, **track 2/chunk 1** will contain 31 contiguous samples, **track 2/chunk 2** will contain 30 samples _(as will chunks 3 through to 16)_, **track 2/chunk 17** will contain 29 samples, **track 2/chunk 18** will contain 28 samples and so on.