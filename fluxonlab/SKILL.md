---
name: fluxonlab
description: "Work in a member's FluxonLab account through the FluxonLab MCP server: make images, video, speech, music, sound effects and 3D models, write and translate with Labs, find and fill prompts, search licensed sounds, videos and stock images, set up and run FlowHub automations, build web pages in Design Studio, export Motion videos and plan projects. Use when the user mentions FluxonLab, Flux Credits (FC), FlowHub, Labs, Design Studio or a fluxon_ tool, or wants to make media, find a prompt or run a workflow with their FluxonLab account. Explains how to get a price, ask before spending, follow a job and deliver the result."
license: MIT
compatibility: "Needs a FluxonLab account and an app that supports remote MCP servers with OAuth sign-in (https://app.fluxonlab.com/mcp)."
metadata:
  author: "FluxonLab"
  version: "0.4.0"
  homepage: "https://fluxonlab.com/mcp/"
---

# FluxonLab

The FluxonLab tools start with `fluxon_` and act on the signed-in member's own account. Your app may show them with a
prefix, such as `mcp__fluxonlab__fluxon_account_summary`.

If you see no `fluxon_` tools, the account is not connected yet. Follow [connect.md](references/connect.md).

## Rules for every task

1. **Price first, then a yes, then the job.** Tell the member the amount in Flux Credits (FC) and wait for a clear yes
   before you call a tool that spends. Asking for a price never spends anything.
2. **One yes covers one job.** Ask again when the request or the amount changes.
3. **Send a new UUID as `requestId` with each new call.** Every tool that creates, changes or spends needs one. When a call
   times out or fails to answer, repeat it with the same `requestId` and the same input. FluxonLab then recognizes the retry
   and does nothing twice.
4. **Never resubmit a job in `unknown_outcome` or `reconciling`.** FluxonLab is checking the result with the provider, and
   the FC stay reserved until that is settled. Stop polling and tell the member. Read the status again when they ask.
5. **Read, do not guess.** Take ids, models, prices and input fields from the tools. They change.
6. **Keep download links and connection tokens private.** Show a download link only to the member.

## Start here

Call `fluxon_account_summary` for the plan and the FC balance. Read it again after a paid job, before you name a balance. The
plan key `studio` is called Scale when you talk to the member.

Then pick the path for the job:

| The member wants | Use | Plan | Spends FC |
|---|---|---|---|
| An image, a video, speech, music, a sound effect, a 3D model | [A service job](#run-a-service) | Free and up | Yes |
| Copy, a translation, a summary, a document check, data or code help | [Labs text](references/recipes.md#labs-text) | Free and up | Yes |
| A ready prompt | [Prompt library](references/recipes.md#prompts) | Search on Free, full text on Creator, Pro or Scale | No |
| A sound, a video clip or a stock image | [Media libraries](references/recipes.md#media-libraries) | Free and up | No |
| An automation | [FlowHub](references/recipes.md#flowhub) | Search on Free, the rest on Creator, Pro or Scale | Runs do |
| A web page | [Design Studio](references/recipes.md#design-studio) | Catalog on Free, building on Creator, Pro or Scale | After the free daily pages |
| The files of a Motion video | [Motion](references/recipes.md#motion) | Creator, Pro or Scale | No |
| A project, its files or its calendar | [Projects](references/recipes.md#projects) | Free and up | No |

If none of these fits, call `fluxon_capabilities_list` with a short `query`. It lists what this account can do.

## Run a service

The same six steps work for all media services.

1. **Find the service.** Call `fluxon_capabilities_list` with `"family": "media-service"` and a `need` from its list, for
   example `generate-image`, or with a `query`. Service ids look like `service.text-to-image`.
2. **Read its input.** Call the same tool with `"ids": ["service.text-to-image"]` and `"detail": "full"`. `input.schema`
   describes the exact `request`. `fluxon_services_list` shows the models and their prices.
3. **Get a price.** Call `fluxon_service_quote` with the `request`. Keep the `quoteRef`. The amount is `price.amount` in FC.
   A quote is valid until `expiresAt`, at most five minutes.
4. **Ask.** Tell the member what you will make, with which model, for how many FC, and what is left of the balance.
5. **Start it.** After the yes, call `fluxon_job_create` with the identical `request`, the `quoteRef` and a new `requestId`.
   If the quote has expired, get a new one. Ask again if the amount changed.
6. **Follow it and deliver.** Read `fluxon_job_get` until `state` is `succeeded`, `failed` or `cancelled`, or until rule 4
   applies. Wait about 10 seconds between reads for an image and 30 seconds for video or 3D. After `succeeded`, call
   `fluxon_outputs_list` with the `jobId` and the `serviceId` for the files and their download links. After `failed` or
   `cancelled`, tell the member what happened and what `charge` shows.

**Services that start from a file** need an id in a field ending in `AssetId`, for example `imageAssetId` in photo editing,
upscaling or dubbing. Get that id first, as [files.md](references/files.md) describes: with `fluxon_upload_link_create` for a
file the member has, or with `fluxon_output_reuse` for a file an earlier job made. Neither spends FC. These services need only
text: `text-to-image`, `text-to-video`, `text-to-speech`, `sound-effects`, `music-generation` and `text-to-3d`.

Example, one square image. First the price:

<!-- example: fluxon_service_quote -->
```json
{
  "request": {
    "service": "text-to-image",
    "parameters": {
      "prompt": "A ceramic coffee mug on a pale oak table, soft morning light",
      "width": 1024,
      "height": 1024
    }
  }
}
```

After the member's yes, with the `quoteRef` you received:

<!-- example: fluxon_job_create -->
```json
{
  "request": {
    "service": "text-to-image",
    "parameters": {
      "prompt": "A ceramic coffee mug on a pale oak table, soft morning light",
      "width": 1024,
      "height": 1024
    }
  },
  "quoteRef": "6f1c2a34-5b6d-4e7f-8a90-1b2c3d4e5f60",
  "requestId": "0b9d8c7e-6f5a-4b3c-9d2e-1f0a9b8c7d6e"
}
```

When a job fails, its reserved FC are released. Read `charge` in the job: `reserved`, `settled` and `released` show what
happened to the credits.

## When something is refused

| The tool answers | Do this |
|---|---|
| `insufficient_scope` | The connection lacks a permission. Ask the member to reconnect and approve it. |
| `MEMBERSHIP_REQUIRED` or a forbidden tool | The tool needs a Creator, Pro or Scale membership. Say so once, with the [pricing page](https://fluxonlab.com/pricing/). |
| `INVALID_SCHEMA` | Compare your input with the tool's schema, fix it and call again. |
| `FACE_REFERENCE_NOT_ALLOWED` or `OUTPUT_NOT_PROMOTABLE` | This input takes only an image FluxonLab generated itself. See [files.md](references/files.md#pictures-of-people). |
| `DESKTOP_ONLY` | The tool belongs to the Fluxon Bot desktop app. Use another path. |
| A content refusal | Explain it in plain words. Do not rephrase the request to get around it. |

## Read when needed

- [files.md](references/files.md): giving a service a file of the member, or a file an earlier job made.
- [recipes.md](references/recipes.md): step by step for Labs text, prompts, libraries, FlowHub, Design Studio, Motion, projects.
- [credits.md](references/credits.md): which tools spend FC, what each one accepts and how retries work.
- [safety.md](references/safety.md): approvals, outside effects, people in pictures, private links.
- [connect.md](references/connect.md): connecting an app and fixing permissions.
- [tools.md](references/tools.md): all tools with their plan and permission.
