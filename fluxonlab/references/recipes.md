# Recipes

Step-by-step paths for everything that is not a service job. The rules in [SKILL.md](../SKILL.md) apply to all of them:
price first, then the member's yes, then the job, with a new `requestId` for each new job.

- [Labs text](#labs-text)
- [Prompts](#prompts)
- [Media libraries](#media-libraries)
- [FlowHub](#flowhub)
- [Design Studio](#design-studio)
- [Motion](#motion)
- [Projects](#projects)

## Labs text

Labs has over a hundred AI modes for copy, translation, documents, research, data, code and SEO. Each mode has its own input.

1. Call `fluxon_capabilities_list` with `"family": "labs-mode"` and a `query`, for example `translation`.
   A mode id looks like `labs.copy-studio:copy-generation`.
2. Call it again with that id in `ids` and `"detail": "full"`. `input.schema` describes the fields of `input`.
3. Build one `request` and keep it. You need the identical request for the price, the start and the result.
4. Call `fluxon_labs_text_quote`, tell the member the amount and wait for a yes. The final charge depends on the length of
   the answer and is never higher than the quoted amount.
5. Call `fluxon_labs_text_create` with the same `request`, the `quoteRef` and a new `requestId`.
6. Read `fluxon_labs_text_status` every few seconds until the state is `succeeded`, `failed` or `cancelled`. After `succeeded`,
   call `fluxon_labs_text_result` with the `jobId` and the same `request`.

Leave `assets` empty. A Labs text mode takes no file from here: an upload link works for media services only. Ask the member to
paste the text, or send them to [Labs](https://app.fluxonlab.com/labs/) on the website.

`purpose` is the mode id without `labs.`. The `requestId` inside the request belongs to the request. The one beside it
belongs to the start call.

<!-- example: fluxon_labs_text_quote -->
```json
{
  "request": {
    "schemaVersion": "fluxonlab_labs_text_mode_request_v1",
    "requestId": "3e2d1c0b-9a8f-4e7d-8c6b-5a4f3e2d1c0b",
    "inputRevision": "r1",
    "locale": "en",
    "purpose": "copy-studio:copy-generation",
    "modelSelection": "gpt-6-luna",
    "input": {
      "brief": "Two short product texts for a hand-thrown coffee mug, calm and factual",
      "channel": "product-page",
      "voiceProfile": "",
      "variantCount": 2
    },
    "assets": []
  }
}
```

## Prompts

1. Search with `fluxon_catalog_search`: `query`, and if useful `family`, `model` or `locale`. The search works on every plan and
   returns titles and summaries.
2. Read one with `fluxon_catalog_get` and its `slug`. Note its `version` and its variables.
3. Fill it with `fluxon_prompt_resolve`: the same `slug` and `version`, and the member's values in `variables`.

Steps 2 and 3 need a paid plan. None of the three makes media or spends FC. To use the text, run it as a service job or
give it to the member.

## Media libraries

| Library | Search | Read one |
|---|---|---|
| Sounds and music | `fluxon_sounds_search` | `fluxon_sound_get` |
| Video clips | `fluxon_videos_search` | `fluxon_video_get` |
| Stock images | `fluxon_stock_images_search` | `fluxon_stock_image_get` |

Search with a few concrete words, then narrow with the filters the tool offers. Show two or three candidates with their
links and let the member choose. Each item states its license. When it has a credit line, give it to the member together with
the item.

## FlowHub

FlowHub runs automations. A flow belongs to the member once it is created from a catalog workflow, imported or built in the
editor.

**Find and set up**

1. Search with `fluxon_flowhub_catalog_search`, then read the match with `fluxon_flowhub_workflow_get`. To see which accounts
   it needs before you create anything, call `fluxon_flowhub_import_preview` with the `workflowId` and `"provider": "n8n"`.
2. Create the member's own copy with `fluxon_flowhub_flow_create` and `templateWorkflowId`. For an existing n8n file use
   `fluxon_flowhub_import`. `fluxon_flowhub_flows_list` shows the flows that are already there.
3. Read what is missing with `fluxon_flowhub_setup_get`: values, connections and the AI engine of each step.
4. Ask the member for the values and save them with `fluxon_flowhub_setup_set`. Connections come from
   `fluxon_flowhub_connections_list`. The member adds a new key or account on the FlowHub connections page, never in the chat.

**Run**

1. Call `fluxon_flowhub_run_prepare` with the `flowId` and the run `input`. It starts nothing and costs nothing.
2. If `preparationId` is empty, tell the member what blocks the flow and go back to the setup.
3. Tell the member the ceiling (`fcCeiling`) and everything the run writes outside FluxonLab (`effects`), such as a mail or a
   row in a sheet. Wait for a yes.
4. Call `fluxon_flowhub_run_start` with the `preparationId`, `acceptFc` set to exactly that ceiling and a new `requestId`.
   A preparation is valid for 15 minutes.
5. Read `fluxon_flowhub_run_get` every 10 to 30 seconds until the state is `completed`, `failed` or `cancelled`. A state that
   starts with `waiting_` can last for hours: tell the member what the run waits for and stop polling. After `unknown_outcome`
   do not start the run again, because its outside effects may already have happened.
6. Tell the member the result and the FC that were `settled`. Fetch files with `fluxon_flowhub_run_artifact_get`.

The run is charged by real use, up to the ceiling.

**Schedule**

1. Ask the member for the day, the time and the time zone.
2. Prepare the flow once, with the `input` the schedule will use, to learn the ceiling and the outside effects.
3. Tell the member that every later run can spend up to that amount, how often it runs and what it writes outside FluxonLab each
   time, for example a mail every Monday at 9:00. Wait for a yes.
4. Call `fluxon_flowhub_schedule_set`. The shortest interval is 15 minutes.

<!-- example: fluxon_flowhub_schedule_set -->
```json
{
  "requestId": "5d4c3b2a-1908-4f7e-9d6c-5b4a39281706",
  "flowId": "flow-1a2b3c4d",
  "enabled": true,
  "cron": "0 9 * * 1",
  "timezone": "Europe/Vienna",
  "acceptFcPerRun": 12
}
```

The same tool pauses a schedule with `"enabled": false`.

## Design Studio

Page Builder writes a page from a brief. The first generations of each day are free, further ones cost FC. The builder tools
take their fields inside `payload`.

1. `fluxon_design_projects_list` shows the projects and what is left of today's free generations. Its `payload` is `{}`.
2. Create the project with `fluxon_design_project_create`: `kind` (`website`, `landing` or `component`), `title`, `brief`,
   `locale`. It already has its start page, with the slug `index`. Take the `projectId` and the `pageId` from the answer.
3. Only a `website` takes more pages. Add one with `fluxon_design_page_create`: `projectId`, `title`, `slug`.
4. Ask for the price with `fluxon_design_quote`: `projectId`, `pageId`, `prompt`, `deviceType` (`DESKTOP`, `TABLET` or `MOBILE`).
   The answer has `mode` (`free` or `fc`), `amount` and `expiresAt`, five minutes later.
5. After the yes, call `fluxon_design_generate` with the `quoteId` and `"acceptFc": true`. Here `acceptFc` is yes or no, not
   an amount.
6. Read `fluxon_design_job_get` until `status` is `succeeded`, `failed` or `cancelled`. `uncertain` means FluxonLab is still
   checking: wait, and do not start another job. After `succeeded`, pass the `revisionId` of the job and the `projectId` to
   `fluxon_design_preview` and give the member the HTML file. Scripts are off in it.
7. A change, even of one headline, makes a new version of the page and has its own price. Call `fluxon_design_revision_quote`
   with the same four fields, say in `prompt` what should change and what should stay, and tell the member the price. After the
   yes, repeat steps 5 and 6. A project runs one job at a time.
8. `fluxon_design_export` downloads the code as a ZIP file. `fluxon_design_projects_list` shows whether the plan includes it.

<!-- example: fluxon_design_project_create -->
```json
{
  "requestId": "7c6b5a49-3827-4615-9403-f2e1d0c9b8a7",
  "payload": {
    "kind": "landing",
    "title": "Mug workshop",
    "brief": "One page for a weekend pottery workshop in Vienna: date, price, what you make, a booking button",
    "locale": "en"
  }
}
```

For ideas before building, search themes, components, landing pages and presets with `fluxon_design_catalog_search`.

## Motion

These tools read and export Motion videos that already exist. Each of them needs the `rootJobId` of the video. This connection
has no search for it: when the conversation does not have the id, send the member to the video in Labs.

1. `fluxon_motion_status` shows the state of the video and its latest render.
2. `fluxon_motion_sources_list` and `fluxon_motion_source_get` show the saved versions with their code.
3. `fluxon_motion_outputs` lists the finished files of a version.
4. `fluxon_motion_export` returns a private download: `zip` for the source (`renderId` null), `mp4` or `webm` for a finished
   render (with its `renderId`).

## Projects

A project keeps outputs, flows, sites, prompts and a planning calendar together. It spends no FC.

1. Look with `fluxon_projects_list` before you create a second project with the same purpose.
2. Create one with `fluxon_project_create`.
3. Link work with `fluxon_project_items_add`: `product`, `kind`, `ref` (the id in its product) and a readable `title`.
4. Read the calendar with `fluxon_project_calendar_list`, then plan a post or a milestone with
   `fluxon_project_calendar_upsert`. It only plans. Nothing is published by FluxonLab. `plannedAt` is UTC: convert it from the
   member's time zone, which goes into `timezone`. To change an entry, send its `id` and its revision as
   `expectedEntryRevision`.
5. When you change or archive a project, send the current `revision` as `expectedRevision`. On `revision_conflict` read the
   project again and repeat the change.

<!-- example: fluxon_project_calendar_upsert -->
```json
{
  "requestId": "8e7d6c5b-4a39-4281-b706-15f4e3d2c1b0",
  "projectId": "1f2e3d4c-5b6a-4798-8a6b-5c4d3e2f1a0b",
  "entry": {
    "kind": "post",
    "channel": "instagram",
    "plannedAt": "2027-02-02T09:00:00.000Z",
    "timezone": "Europe/Vienna",
    "title": "Café launch: opening day",
    "status": "draft"
  }
}
```
