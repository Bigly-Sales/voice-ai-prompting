# Memory of Earlier Calls

A memory tells the bot about earlier calls and meetings with the same contact. An Intro
picks one, and the platform adds its text to the **end** of the prompt. There is no
`{memory}` variable: never write one.

It is added on outbound and inbound phone calls. Never on web calls, and not for a
contact with no history, so the Intro must still work on a first call.

## Set it up over MCP

Tools: `tenant_ai_memories` (read), `tenant_ai_memories_update` (write, confirmation
`APPLY_TENANT_AI_MEMORIES_UPDATE`, handshake as in `platform-mcp.md`).

1. **Create:** `tenant_ai_memories_update`. Only `name` is required.
2. **Check:** `tenant_ai_memories`, `preview_contact` (`id`, `contact_id`, optional
   `direction`). Returns the exact text the bot gets and why a call or meeting was left
   out. `tenant_ai_call_context_preview` does not show the text.
3. **Attach:** set `ai_memory_id` on the Intro (`tenant_ai_intros_update`). Null removes it.

A memory is shared: a change or a delete affects every Intro that uses it. `delete`
without the confirmation deletes nothing and names those Intros. Tell the user first.

## Settings

| Field | What it does | Default |
| --- | --- | --- |
| `calls_count` | Latest calls to use, 1 to 5 | 3 |
| `max_age_days` | Older calls and past meetings are ignored, 1 to 365 | 90 |
| `answered_only` | Only calls a person answered | on |
| `memory_text` | Written once; places `{calls}` and `{meetings}` | below |
| `call_text` | Written once per call | below |
| `meeting_text` | Written once per meeting | below |
| `memory_text_inbound`, `call_text_inbound`, `meeting_text_inbound` | Inbound wording; null = same as outbound | null |

## Variables

| Text | Variables |
| --- | --- |
| `memory_text` | `{calls}`, `{meetings}` |
| `call_text` | `{call_date}`, `{days_ago}`, `{duration}`, `{tag}`, `{summary}`, `{qna}`, `{transcript}` |
| `meeting_text` | `{meeting_title}`, `{meeting_date}`, `{meeting_duration}`, `{meeting_status}`, `{meeting_assigned_to}` |

- `{qna}`: one `Q: … A: …` line per answered question.
- `{transcript}`: the newest call only, and long. Leave it out by default.
- `{meetings}`: at most 3, upcoming first. Cancelled and closed ones are left out.
- Card numbers, security codes and credit scores in digits arrive as `[masked]`.

## Default texts

```
## Earlier calls and meetings with this contact
Do not ask again what they already answered on an earlier call. Do not read this section aloud.

{calls}

Meetings with this contact:
{meetings}

If the contact corrects something from an earlier call, use the new answer.
```

```
Call on {call_date} ({days_ago} days ago, {duration}). Tag: {tag}.
Summary: {summary}
Questions and answers:
{qna}
```

```
"{meeting_title}" on {meeting_date} ({meeting_duration}) with {meeting_assigned_to}. Status: {meeting_status}.
```

## Writing the texts

- Keep "do not ask again" and "do not read aloud".
- Say what to do with earlier answers, not only what is known.
- Set the inbound texts only when the inbound flow differs.
- Start with 3 calls and no transcript.
