# Files

Services that edit, enlarge, dub, transcribe or rebuild something need a file. Its id goes into the field of the request that
ends in `AssetId`. There are two ways to get one. Both are free, and both keep the file in the member's own account.

## A file of the member

1. Call `fluxon_upload_link_create` with the `serviceId` that will use the file, for example `background-removal`. Add
   `locale` (`en`, `de` or `tr`) when you know the member's language.
2. Give the member `pageUrl` as a link, and say which file you need. `accepts` lists the formats, `maxImageBytes`,
   `maxMediaBytes` and `maxMediaSeconds` the limits of this service. Tell the member when a recording has to be short.
3. Wait until the member writes that the file is uploaded. Do not poll while you wait.
4. Call `fluxon_upload_get` with the `uploadId`. When `state` is `ready`, `file.assetId` is the id. For a recording,
   `file.durationMs` is the value for `sourceDurationMs`.
5. Go on with the price, the yes and the job, as in [SKILL.md](../SKILL.md#run-a-service).

A link takes one file and works for 30 minutes. For a second file, such as the mask of an inpainting job, make a second link.
After a wrong file, make a new one.

**When your app can read the file itself**, for example on the member's computer, send its bytes instead of asking the member
to open the page. Use only a file the member named for this job:

```bash
curl --fail-with-body --upload-file photo.jpg "<uploadUrl>"
```

One request carries up to 100 MB. Give the member the page for a larger file: it sends files up to `maxMediaBytes` in parts.

The answer holds the same `assetId`. Treat both addresses like a password until they are used: whoever has one can add a file
to this account.

## A file an earlier job made

1. Read the job's files with `fluxon_outputs_list`. Each has an `outputId`.
2. Call `fluxon_output_reuse` with the `jobId`, the job's `serviceId`, the `outputId`, and `forServiceId`, the service that will
   use the file next.
3. `file.assetId` is the id for the next request. If `state` is `waiting`, a long recording is still being copied: read it with
   `fluxon_upload_get` after half a minute.

The member needs no download and no upload in between. The next job still has its own price and its own yes.

## Pictures of people

Four inputs take only images FluxonLab generated itself, so that nobody's photo is animated or dressed: the image of
`image-to-video` and of `video-motion-transfer`, the person in a `virtual-try-on`, and the reference images of an `image-editing`
job. An uploaded photo, or a result made from one, is refused there with `FACE_REFERENCE_NOT_ALLOWED` or `OUTPUT_NOT_PROMOTABLE`.
Do not ask for a photo in these places. Offer to generate the image first with `text-to-image`, then pass it on with
`fluxon_output_reuse`. The picture an edit works on, the garment of a try-on and the driving video of a motion transfer can be
uploaded.

## When a file is refused

| The tool or the address answers | Do this |
|---|---|
| `MEDIA_FORMAT_UNSUPPORTED` | The service does not take this format. Ask for one from `accepts`. |
| `MEDIA_TOO_LARGE` | Ask for a smaller or shorter file. An enlarged image can be too large to go in again. |
| `MEDIA_DURATION_INVALID` | The recording is longer than `maxMediaSeconds`. Ask for a shorter one. |
| `UPLOAD_NOT_FOUND` | The `uploadId` is wrong or older than a day. Make a new link. |
| `state` is `expired` | Nobody used the link in time. Make a new one when the member is ready. |
| `output_not_found` or `OUTPUT_NOT_FOUND` | The `outputId` does not belong to this job. Read `fluxon_outputs_list` again. |
