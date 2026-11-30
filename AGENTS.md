<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.

## What Lovable manages

Rules outside this block are the project's own. Change the pieces below in
Lovable, not by hand. With the [Lovable MCP](https://mcp.lovable.dev)
connected, `send_message` asks Lovable to do it; otherwise ask the user to
use the editor.

- **Database.** Do not add or edit `supabase/migrations/` or `drizzle/`.
  Ask Lovable to change the schema.
- **Generated files.** Do not edit a file whose header says it is automatically
  generated.
- **AI gateway.** Keep model calls on Lovable's gateway, and keep
  `LOVABLE_API_KEY` out of browser code.
- **Connectors.** Lovable provides native connectors. `list_connectors` shows
  which are enabled; `add_connector` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->

## Project rules
- Prices live only in `src/lib/catalog.ts`; server functions compute booking amounts from it, never from browser input.
- Public booking writes go through `src/lib/booking.functions.ts` (server, admin client); customers read their own data via RLS matched on their signed-in email (`my_customer_ids()`).
- Unpaid holds expire by time (`hold_expires_at`), counted live by `session_spots_taken`; no cleanup job needed.
- WhatsApp sending lives in `src/lib/whatsapp.server.ts` and stays off until a provider key is added.
- Classes uses a local row renderer for schedule accents; keep shared List unchanged so other pages retain their presentation.
- The guide lives at `/guide` and reuses shared teacher and contact components to keep its presentation consistent with the studio.
- Hero photo spaces use PhotoPlaceholder (requiring alt when src is supplied); Teacher and Guide share PortraitPlaceholder so image geometry stays consistent without captions.
- Main navigation is a left sidebar on lg+ and a Menu-button panel below lg (src/components/site.tsx), rendered in __root.tsx beside a min-w-0 content column so wide content never scrolls the page.
