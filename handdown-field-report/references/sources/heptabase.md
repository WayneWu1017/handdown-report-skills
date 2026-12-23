# Source Adapter: Heptabase (Optional)

Use this adapter **only** when Heptabase MCP is active and the user either maintains their raw evaluations on Heptabase or explicitly asks to organize/archive/read Heptabase cards. Store personal whiteboard IDs, archive board names, and reference card names inside **Heptabase Space Instructions** (`read_space_instructions`), never inside shared skill files.

## Session Prerequisites

Before any Heptabase operation in a session:
1. Call `read_space_instructions` to retrieve the user's configured main whiteboard, archive whiteboard, hardware profile card, section naming convention, and card placement rules.
2. Call `read_system_manual_page` for `concepts`, `hepta_markdown`, and `whiteboard_layout`.

If Space Instructions do not specify a raw field-report whiteboard or archive whiteboard, ask the user once where their raw evaluation cards live (or fall back to `local-markdown.md` if they prefer local files).

## Optional Cleanup: Organize Raw Cards ("整理實測卡片" / "整理 Heptabase 卡片")

> **Skip this cleanup** if the card on the whiteboard was exported by `handdown-collect-report` and already follows the Raw Evaluation Note Template in `../templates.md`.

1. **Inspect whiteboards**: Call `read_whiteboard` (`mode: "content"`) and `read_whiteboard_layout` on both the main whiteboard and the archive whiteboard named in Space Instructions.
2. **Resolve machine profile from Section**:
   - Check each raw card's enclosing Section on the main whiteboard. Match hardware against the hardware profile card (if defined in Space Instructions) and `docs/reports/hardware-profiles.md` (if present). Do **not** create a separate profile code for OS Build updates.
   - If unsectioned or a new machine appears, inspect local hardware if this machine ran it, or ask once; then sync hardware/engine/model rows between the hardware profile card and `docs/reports/hardware-profiles.md` (hardware only in the machine row; omit OS Build tails, driver versions, IP/port, and local disk paths).
3. **Identify raw cards**: Cards on the main whiteboard (excluding Space Instructions and any reference cards defined in Space Instructions) lacking the Raw Evaluation Note Template in `../templates.md`.
4. **Create clean replacement card**: Call `create_object` (`objectType: "card"`) using `../templates.md` §1. Keep full project/file details on the private Heptabase card, record `雲端環境`, `推論機` (inference host only), and `任務類型` (6 fixed tags), and separate factual results from Section 4 suggestions.
5. **Archive the old raw card**:
   - Prefix the old card's H1 with `[原始] ` via `edit_note_card_content`.
   - Move the old card placement from the main whiteboard to the archive whiteboard via `move_whiteboard_objects_across_whiteboards`.
6. **Place & verify**: Place the new card inside its machine Section (`place_whiteboard_objects`), run `fitToContent` (`resize_whiteboard_objects`), refit the enclosing Section if needed, and verify with `screenshot_whiteboard` and `lint_whiteboard`.

## Discovery: Find Unrecorded Cards on the Whiteboard

1. Scan existing field reports (`docs/reports/field/*.md`, excluding `README.md` and `hardware-profiles.md`) for both `<!-- heptabase-card-id: <uuid> -->` and `<!-- recorded-task-ids: ... -->`.
2. Read the main whiteboard configured in Space Instructions (`read_whiteboard` with `mode: "content"`), and check `search_by_keyword` for any unplaced/duplicate evaluation cards (for example, re-exported copies carrying `recorded-task-ids`). Never place Space Instructions cards on a whiteboard or treat reference cards as evaluation reports.
3. **Duplicate guard**: A card re-exported from old task records can match a report written before `recorded-task-ids` existed. Compare date, task count, wall time, and `+lines` with existing reports before writing. Prefix confirmed duplicates with `[重複] ` and move them to the archive whiteboard.
4. Any other non-archived field evaluation card whose UUID has no `<!-- heptabase-card-id: <uuid> -->` (and whose `recorded-task-ids` are not yet recorded) is unrecorded.
5. Bidirectionally sync any new or updated machine, engine, or model profile between the Space's hardware profile card and `docs/reports/hardware-profiles.md` (without IP/port or local disk paths).
6. In the original published report (`docs/reports/field/YYYY-MM-DD-<version>-<stack-slug>.md`), record the source card UUID ONLY in `<!-- heptabase-card-id: <uuid> -->` (never in filenames, H1 titles, overview links, or English translations). Optionally preserve `<!-- recorded-task-ids: ... -->` in the original as well.
