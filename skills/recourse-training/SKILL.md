---
name: recourse-training
description: Author software training courses, interactive software simulations, storyboards, translations, share links, and SCORM 1.2 packages in Recourse via the Recourse MCP server. Use when the user wants to create, edit, translate, publish, or export training material in Recourse.
---

# Recourse training authoring

Use the Recourse MCP server (`recourse`) to build and maintain software training courses and interactive simulations directly from Cursor.

## Workspace selection

1. Call `list_workspaces` first when the user has not specified a workspace.
2. If more than one workspace exists, ask which workspace to use and pass its id as `workspace` on subsequent calls.

## Planning and generating a new course

1. Call `create_storyboard` with the topic, audience, and any source ids from `list_sources`.
2. Show the drafted outline (`get_storyboard`) to the user and revise with `update_storyboard` before generating.
3. Once approved, call `generate_course` and track progress with `get_generation_status` (or `get_job` if the call returns `{status: "running", job_id}`).

## Editing an existing course safely

1. Find the course with `list_courses` and inspect it with `get_course`.
2. Open a draft with `open_draft`. It returns a `draft_id`, positional aliases (`p1`, `b7`), and `block_catalog`.
3. Apply changes with `apply_course_edits` in one or more atomic batches.
4. Save once with `commit_course_draft`. Check any returned media warnings.
5. To restore an earlier version, check `list_revisions` and use `revert_course`.

## Interactive simulations, sharing, and exports

- **Simulations**: Use `list_simulations`, `get_simulation`, `create_simulation` (track with `get_simulation_job`), `edit_simulation`, and `duplicate_simulation`.
- **Translations**: Use `list_translations`, `create_translation`, and `regenerate_translation` to maintain multi-language versions.
- **Publishing**: Confirm with the user before calling `publish_course` or `publish_simulation`, as both create public learner share links. Use `get_learner_results` to inspect completions and scores.
- **Exports**: Use `export_scorm` for SCORM 1.2 LMS packages and `export_simulation_doc` for step-by-step PDF or Word guides.
- **Product help**: Call `search_help` for questions about how Recourse works.
