# FluxonLab tools

The 81 tools an assistant uses, generated from the MCP server. "Free" tools work on every plan, "Paid" tools need a Creator, Pro or Scale
membership. The words after the plan are the permission the connection needs. Your app shows the input of each tool.

## Account and capabilities

- `fluxon_services_list` (Free; catalog:read): List the FluxonLab media services (images, speech, music, video, 3D and more) with their models and a starting price.
- `fluxon_account_summary` (Free; jobs:read): Read your plan, what it includes, any trial, and your Flux Credit (FC) balance: available, reserved, monthly allowance and when it resets.
- `fluxon_skill_get` (Free; catalog:read): Get the FluxonLab skill to install in this AI app: SKILL.md and its reference files with their SHA-256, the version, and where apps keep skills.
- `fluxon_capabilities_list` (Free; catalog:read): List what FluxonLab can do for you: services, Labs modes, Design Studio, FlowHub, prompts and more.

## Paid services (quote, then job)

- `fluxon_service_quote` (Free; services:run): Get the FC price of one service request before you run it.
- `fluxon_job_create` (Free; services:run): Run a service and charge the FC of an accepted quote. **Spends FC.**
- `fluxon_job_get` (Free; jobs:read): Read one of your service jobs: its state and the FC it used.
- `fluxon_jobs_list` (Free; jobs:read): List your service jobs one page at a time, optionally for one service.
- `fluxon_job_cancel` (Free; services:run): Ask for one of your running service jobs to stop.
- `fluxon_outputs_list` (Free; outputs:read): List the files a finished service job made, each with a short-lived download link.

## Files for a service

- `fluxon_upload_link_create` (Free; assets:write): Get a one-time link for a file that a service needs, such as the photo to edit or the video to dub.
- `fluxon_upload_get` (Free; assets:write): Read whether the file of an upload link has arrived.
- `fluxon_output_reuse` (Free; assets:write, outputs:read): Turn a file that one of your finished jobs made into the input of the next job, for example a generated image into an upscale or a video into a dubbing.

## Prompt library

- `fluxon_catalog_search` (Free; catalog:read): Search the public FluxonLab prompt library for creative prompts by words, family, topic, model and tags.
- `fluxon_catalog_get` (Paid; prompts:read): Read one prompt of the FluxonLab prompt library with the variables it declares, in the language you ask for.
- `fluxon_prompt_resolve` (Paid; prompts:resolve): Fill the variables of one prompt version and return the finished prompt text.

## Sound library

- `fluxon_sounds_search` (Free; catalog:read): Search the FluxonLab sound library (music and sound effects) by words, catalogue, category, length and loops.
- `fluxon_sound_get` (Free; catalog:read): Read one sound of the FluxonLab sound library by id: title, catalogue, length, license, credit line, a public preview link and the library page link.

## Video library

- `fluxon_videos_search` (Free; catalog:read): Search the FluxonLab video library by words, theme, orientation, loops, people and length.
- `fluxon_video_get` (Free; catalog:read): Read one video of the FluxonLab video library by id, with its details, license, credit line and links.

## Stock images

- `fluxon_stock_images_search` (Free; catalog:read): Search FluxonLab stock images for pages and apps you build, by words in the description (English, German or Turkish) or by category.
- `fluxon_stock_image_get` (Free; catalog:read): Read one FluxonLab stock image by id: category, size, description, license, credit line or source page and photographer, and the image link.

## Labs text tools

- `fluxon_labs_text_quote` (Free; services:run): Get the price of one Labs AI text mode (copy, translation, documents, research, data, code, SEO and more).
- `fluxon_labs_text_create` (Free; services:run): Run a Labs AI text mode and charge the FC of an accepted quote. **Spends FC.**
- `fluxon_labs_text_cancel` (Free; services:run): Ask for one of your running Labs text jobs to stop.
- `fluxon_labs_text_status` (Free; jobs:read): Read one Labs text job: its state and the FC charge (quoted, reserved, settled, released).
- `fluxon_labs_text_result` (Free; outputs:read): Read the result of a finished Labs text job.

## Motion (code-native video)

- `fluxon_motion_generation_cancel` (Paid; services:run): Ask for a running Motion generation job to stop.
- `fluxon_motion_source_get` (Paid; jobs:read): Read one saved version of a Motion project with its code, storyboard and the assets it uses.
- `fluxon_motion_sources_list` (Paid; jobs:read): List the saved versions of one Motion project, one page at a time.
- `fluxon_motion_status` (Paid; jobs:read): Read the state of a Motion generation job, its saved source and one render, with progress.
- `fluxon_motion_render_cancel` (Paid; services:run): Ask for a running Motion render to stop.
- `fluxon_motion_outputs` (Paid; outputs:read): List the files a saved Motion version has: the editable source ZIP and the rendered videos.
- `fluxon_motion_export` (Paid; outputs:read): Get a short-lived private download link for the editable source ZIP of a Motion version, or for one of its rendered MP4 or WebM videos.

## Design Studio

- `fluxon_design_catalog_search` (Free; catalog:read): Search the Design Studio catalog of themes, components, landing pages and text web-design presets.
- `fluxon_design_catalog_get` (Free; catalog:read): Read the metadata and access rules of one Design Studio item or text preset by kind and slug.
- `fluxon_design_preset_get` (Paid; designs:read): Read one exact version of a web design preset with its source and rights context.
- `fluxon_design_projects_list` (Paid; designs:read): List your Design Studio builder projects, your free generation allowance and whether your plan can export code.
- `fluxon_design_project_get` (Paid; designs:read): Read one of your builder projects with its pages and revisions.
- `fluxon_design_project_create` (Paid; designs:write): Create a private Design Studio builder project from a brief.
- `fluxon_design_context_update` (Paid; designs:write): Change the design direction of one of your projects.
- `fluxon_design_page_create` (Paid; designs:write): Add another page to one of your builder projects.
- `fluxon_design_quote` (Paid; designs:generate): Get the price of generating a page for a prompt and a device: your free allowance or an FC amount.
- `fluxon_design_revision_quote` (Paid; designs:generate): Get the price of another version of a page that already has one.
- `fluxon_design_generate` (Paid; designs:generate): Generate a page from a quote you accepted, and charge your allowance or FC for it. **Spends FC.**
- `fluxon_design_job_get` (Paid; designs:read): Read one builder job: its status and, when it succeeded, the revisionId of the version it made.
- `fluxon_design_job_cancel` (Paid; designs:generate): Ask for one of your running builder jobs to stop.
- `fluxon_design_preview` (Paid; designs:read): Read one revision of your project as an HTML preview file.
- `fluxon_design_export` (Paid; designs:export): Download the code of one of your builder projects as a ZIP file whose bytes are verified.

## FlowHub workflows

- `fluxon_flowhub_catalog_search` (Free; catalog:read): Search the FlowHub catalog of ready-made automation workflows by words, category and page.
- `fluxon_flowhub_workflow_get` (Paid; flowhub:read): Read the details and access status of one catalog workflow by its workflowId.
- `fluxon_flowhub_flows_list` (Paid; flowhub:read): List the flows you saved in the FlowHub editor, one page at a time.
- `fluxon_flowhub_flow_get` (Paid; flowhub:read): Read one of your saved flows with its full graph of nodes and connections.
- `fluxon_flowhub_flow_create` (Paid; flowhub:write): Create a new flow draft in your FlowHub, empty or copied from a catalog workflow.
- `fluxon_flowhub_flow_save` (Paid; flowhub:write): Save changes to one of your flow drafts.
- `fluxon_flowhub_import` (Paid; flowhub:write): Import an n8n workflow you supply as JSON into a new draft of your own.
- `fluxon_flowhub_import_preview` (Paid; flowhub:read): Check how well one catalog workflow converts to a provider format before you import it.
- `fluxon_flowhub_export` (Paid; flowhub:download): Export one of your flows as an n8n JSON file.
- `fluxon_flowhub_run_prepare` (Paid; flowhub:read): Check whether one of your flows can run now, before you start it.
- `fluxon_flowhub_run_start` (Paid; flowhub:run): Start a run of a prepared flow and charge its FC use to your balance. **Spends FC.**
- `fluxon_flowhub_run_get` (Paid; flowhub:read): Read one run: its state, a summary of the steps, a small result, references to produced files, and the FC ceiling, reserved, settled and released.
- `fluxon_flowhub_runs_list` (Paid; flowhub:read): List your flow runs, newest first: manual, MCP, scheduled and webhook runs.
- `fluxon_flowhub_run_cancel` (Paid; flowhub:run): Ask for a running flow run to stop.
- `fluxon_flowhub_run_artifact_get` (Paid; flowhub:download): Download one file a run produced.
- `fluxon_flowhub_schedule_set` (Paid; flowhub:run): Turn the schedule of one of your flows on or off, or change it. **Spends FC.**
- `fluxon_flowhub_setup_get` (Paid; flowhub:read): Read what one of your flows needs before it can run: setup values, connections, AI engine choices, run inputs and the FC ceiling per run.
- `fluxon_flowhub_setup_set` (Paid; flowhub:write): Fill in the setup of one of your flows: setup values, one of your connections for each credential step, and the AI engine for each AI node.
- `fluxon_flowhub_connections_list` (Paid; flowhub:read): List the connections you saved in FlowHub, with metadata only: id, kind, preset, label, status, allowed origin and scopes.
- `fluxon_flowhub_download` (Paid; flowhub:download): Download one catalog workflow as a file.

## Projects

- `fluxon_projects_list` (Free; projects:read): List your FluxonLab projects, most recently changed first, one page at a time.
- `fluxon_project_get` (Free; projects:read): Read one project: its name, goal, language, status, revision, brand profile, item counts per kind and the connections it uses (metadata only, never a secret).
- `fluxon_project_create` (Free; projects:write): Create a project with a name, an optional goal, a language and an optional brand profile.
- `fluxon_project_update` (Free; projects:write): Change the name, goal, language or brand profile of one of your projects.
- `fluxon_project_archive` (Free; projects:write): Archive one of your projects, which makes it read only, or restore it with archived false.
- `fluxon_project_items_list` (Free; projects:read): List what is linked to one project, newest first: outputs, assets, sites, flows, runs, prompts and catalog references.
- `fluxon_project_items_add` (Free; projects:write): Link one of your records to a project.
- `fluxon_project_items_remove` (Free; projects:write): Unlink one item from a project.
- `fluxon_project_events` (Free; projects:read): Read the activity of a project after a sequence number: ids, kinds and counts only.
- `fluxon_project_calendar_list` (Free; projects:read): Read the planning calendar of a project in planned order, optionally between two times.
- `fluxon_project_calendar_upsert` (Free; projects:write): Plan or change one calendar entry of a project: a post, content or a milestone.
- `fluxon_project_plan_get` (Free; projects:read): Read the plan Fluxie made for one project, with its steps, their status and price.
