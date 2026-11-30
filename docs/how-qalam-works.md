# How Qalam works: guide for the phone version

This guide explains how to load, write and submit pieces, and how the rest of Qalam fits around them. It describes the code on `main` at commit `b57a69a` (28 November 2026). For colours, type and components, see [DESIGN.md](../DESIGN.md).

The live database wasn't checked for this guide. Anything marked **Check** needs confirming in Supabase, using the queries in [section 11](#11-check-the-live-database).

## 1. The short version

- **Use the same Supabase project as the website.** Accounts, pieces, likes and comments will then be shared. There is no general API for pieces: the website talks to Supabase directly, and so can the app.
- **Pieces are in the `drafts` table**, even after they're published. The public can read those with `status = 'published'`.
- **Writers submit pieces, and admins publish them.** The app should never set a piece to `published`.
- **Database rules are the real protection.** Supabase's Row Level Security (RLS) decides which rows each person can read or change. Hiding a button doesn't protect data.

```text
Phone app ──┐
            ├── Supabase ── accounts, database, images
Website ────┘      │
   │               └── new submission → website → email to admins
   └── website server routes ── feedback, review emails, daily digest
```

### Before launch

Sort these out before the app goes public. The first two already affect the website.

1. **Anonymous authors can be identified.** The public can read `user_id` on anonymous pieces. See [section 5](#5-keep-anonymous-writers-anonymous).
2. **Writers may be able to skip review.** Published pieces can be edited without another review. **Check** whether the database also lets writers set `status` to `published` themselves. See [section 6](#6-write-and-submit-a-piece).
3. **The repo can't recreate the database.** The setup for `drafts`, `profiles` and image storage is missing. **Check** the live rules before relying on them.

### Which kind of phone version?

- **Phone layout of the current website:** Keep using the existing code and [`lib/supabase/client.ts`](../lib/supabase/client.ts). You don't need a new connection or sign-in system, but the data and privacy rules below still apply.
- **Separate app:** Follow this whole guide. The examples use TypeScript. Section 2 sets up React Native with Expo, and most other examples also work anywhere `supabase-js` runs. Swift, Kotlin and Flutter have Supabase libraries that can make the same requests.

## 2. Connect the app

Use the website's Supabase URL and public anon key. In Expo, name them:

```text
EXPO_PUBLIC_SUPABASE_URL=
EXPO_PUBLIC_SUPABASE_ANON_KEY=
```

The anon key is designed to be in apps, because RLS limits what it can do. **Never put `SUPABASE_SERVICE_ROLE_KEY`, `RESEND_API_KEY` or `SUPABASE_WEBHOOK_SECRET` in the app.** The service role key bypasses RLS completely.

Install the packages:

```bash
npx expo install @supabase/supabase-js @react-native-async-storage/async-storage react-native-url-polyfill
```

Create one client and use it throughout the app:

```ts
// lib/supabase.ts
import "react-native-url-polyfill/auto";
import AsyncStorage from "@react-native-async-storage/async-storage";
import { createClient } from "@supabase/supabase-js";
import { AppState } from "react-native";

export const supabase = createClient(
  process.env.EXPO_PUBLIC_SUPABASE_URL!,
  process.env.EXPO_PUBLIC_SUPABASE_ANON_KEY!,
  {
    auth: {
      storage: AsyncStorage,
      persistSession: true,
      autoRefreshToken: true,
      detectSessionInUrl: false,
    },
  }
);

// Refresh sign-in only while the app is open.
AppState.addEventListener("change", (state) => {
  if (state === "active") supabase.auth.startAutoRefresh();
  else supabase.auth.stopAutoRefresh();
});
```

Don't copy the website's `createBrowserClient` into a native app. It keeps the session in browser cookies.

## 3. How the data fits together

### Pieces: `drafts`

The repo doesn't include the original setup for this table. These fields come from later migrations and the website code. **Check** the exact types and defaults.

| Field | What it's for |
|---|---|
| `id` | Piece ID. The database uses `bigint`, so treat it as a number in the app. Some website types wrongly call it a string. |
| `user_id` | The writer's account ID. **Private for anonymous pieces.** |
| `title`, `content` | Title and body. `content` is HTML. |
| `tagline` | Optional introduction. The website shows it, but the current editor can't set it. |
| `type` | `article`, `reflection`, `poetry` or `story` (shown as "Short Story"). |
| `tags` | List of text tags. |
| `status` | `draft`, `submitted`, `published` or `rejected`. New pieces rely on the database default, which should be `draft`. **Check** this. |
| `is_anonymous` | Whether to hide the writer's identity. |
| `cover_image_url` | Public image URL, or `null`. |
| `feedback` | Admin's reason for returning a piece. It isn't cleared if the piece is published later. |
| `created_at`, `updated_at` | When it was created and last saved. The editor sets `updated_at`. |
| `submitted_at`, `published_at` | When it was last submitted and published. |
| `view_count`, `is_featured` | Number of views, and whether it's an Editor's Pick. |

### Everything else

| Table | What it stores | Access set by migrations |
|---|---|---|
| `profiles` | `id` (same as the account ID), `display_name`, `bio`, `avatar_url`, `digest_subscribed` | **Check.** The website reads names, bios and photos publicly, and people edit their own profile. |
| `likes` | `draft_id`, `user_id` | Anyone can read them. People add or remove their own. |
| `bookmarks` | `draft_id`, `user_id` | People can only see, add or remove their own. |
| `follows` | `follower_id`, `following_id` | Anyone can read them. People add or remove their own follows, but can't follow themselves. |
| `comments` | `draft_id`, `user_id`, `content`, `parent_id`, `created_at` | Anyone can read comments on published pieces. Signed-in people can add them. People delete their own, and admins can delete any. |
| `notifications` | `recipient_id`, `type`, `draft_id`, `actor_id`, `actor_count`, dates, `read_at` | People can read and update their own. Database triggers create them. |
| `collections` | `title`, `description`, `cover_image_url` | Anyone can read them. Admin functions make changes. |
| `collection_drafts` | `collection_id`, `draft_id`, `position` | Anyone can read them. Admin functions make changes. |
| `competition_contacts` | `draft_id`, `user_id`, `contact` | Entrants manage their own, and admins can read them. Never show these publicly. |

Likes and bookmarks are limited to one per person per piece, and follows to one per pair of people. If an insert returns error `23505`, that like, bookmark or follow already exists.

Deleting a piece also deletes its likes, bookmarks, comments, notifications, collection links and competition contact. Its uploaded image stays in storage.

The migrations are in [`supabase/migrations`](../supabase/migrations). Numbers 0007 and 0012 are missing. **Don't use the database setup on `origin/mvp-test` for the app.** It was never merged into `main` and has a different design, including renaming `drafts` to `posts`.

## 4. Load pieces

### Two rules for public screens

1. **Always filter by `status = 'published'`.** RLS lets signed-in writers read their own unpublished pieces too, and admins can read everyone's. Without the filter, drafts could appear in a public feed.
2. **Choose each field by name.** Never use `select("*")`. It includes old review feedback and the account behind each anonymous piece.

These rules keep private data out of the app's screens, but they don't fix the database problem in section 5.

### Load the journal

This loads 20 pieces at a time, then looks up the writers of non-anonymous pieces only:

```ts
// lib/pieces.ts
import { supabase } from "./supabase";

export type PieceType = "article" | "reflection" | "poetry" | "story";

const PAGE_SIZE = 20;
const CARD_FIELDS =
  "id, title, tagline, type, tags, published_at, is_anonymous, cover_image_url, is_featured, likes(count)";

async function loadWriters(pieces: { id: number; is_anonymous: boolean }[]) {
  const ids = pieces.filter((p) => !p.is_anonymous).map((p) => p.id);
  if (ids.length === 0) return new Map<number, any>();

  const { data: owners, error } = await supabase
    .from("drafts")
    .select("id, user_id")
    .in("id", ids)
    .eq("status", "published")
    .eq("is_anonymous", false);
  if (error) throw error;

  const writerIds = [...new Set(owners.map((o) => o.user_id))];
  if (writerIds.length === 0) return new Map<number, any>();

  const { data: profiles, error: profileError } = await supabase
    .from("profiles")
    .select("id, display_name, avatar_url, bio")
    .in("id", writerIds);
  if (profileError) throw profileError;

  const byId = new Map(profiles.map((p) => [p.id, p]));
  return new Map<number, any>(
    owners.map((o) => [o.id, byId.get(o.user_id) ?? null])
  );
}

export async function getPieces(page = 0, type?: PieceType, tag?: string) {
  let query = supabase
    .from("drafts")
    .select(CARD_FIELDS)
    .eq("status", "published");

  if (type) query = query.eq("type", type);
  if (tag) query = query.contains("tags", [tag]);

  const from = page * PAGE_SIZE;
  const { data, error } = await query
    .order("published_at", { ascending: false })
    .order("id", { ascending: false })
    .range(from, from + PAGE_SIZE - 1);
  if (error) throw error;

  const writers = await loadWriters(data);
  return {
    pieces: data.map((piece) => ({
      ...piece,
      likeCount: piece.likes[0]?.count ?? 0,
      writer: writers.get(piece.id) ?? null,
    })),
    hasMore: data.length === PAGE_SIZE,
  };
}
```

If `writer` is `null`, show "Qalam Writer". The website uses that name for anonymous pieces and for writers without a display name. Don't link anonymous pieces to a profile.

When loading more, skip any piece IDs already in the list. If something is published while someone scrolls, the next page may repeat a piece.

### Open one piece

Add this to `lib/pieces.ts`:

```ts
export async function getPiece(id: number) {
  const { data, error } = await supabase
    .from("drafts")
    .select(`${CARD_FIELDS}, content, view_count`)
    .eq("id", id)
    .eq("status", "published")
    .maybeSingle();
  if (error) throw error;
  if (!data) return null; // Missing or not published

  const writers = await loadWriters([data]);
  return { ...data, writer: writers.get(data.id) ?? null };
}

// Call once each time someone opens a piece, not on every redraw.
export async function recordView(id: number) {
  const { error } = await supabase.rpc("increment_view_count", {
    p_draft_id: id,
  });
  if (error) console.warn("Could not record view", error.message);
}
```

The function adds one view every time it's called, even for the same person. It also works for signed-out readers.

### Show the text safely

`content` is HTML from the Tiptap editor. The toolbar offers paragraphs, two heading levels, bold, italic, underline, lists, quotes and text alignment. Keyboard shortcuts and pasted text can add other formatting, including links, code and dividers.

- **Make it safe first.** The website doesn't clean this HTML before showing it, and edits to published pieces aren't reviewed. Only allow the tags and styles you need, and only `https`, `http` and `mailto` links. If you use a WebView, turn off JavaScript for piece content and open links outside it.
- **Keep the line spacing.** Enter creates a new `<p>`, and an empty `<p>` is a deliberate blank line of 1.75em. Shift+Enter creates a `<br>` within a stanza. Normal paragraphs have no gap between them, but paragraphs containing `<br>` need a 1.75em gap from neighbouring text, unless there's already a blank line. The rules are under `.writing-body` in [`globals.css`](../app/globals.css).
- **Support right-to-left text.** Test Arabic, English and mixed text. The editor detects text direction automatically, but the published page doesn't currently do the same.
- **Reading time** is the number of words divided by 200, rounded, with a minimum of one minute. It needs the full text, so the list above leaves it out to load faster. Show it on the piece, or save it in the database if you want it on cards. See [`readingTime.ts`](../lib/readingTime.ts).

### Other lists

| List | How to load it |
|---|---|
| Editor's Picks | Load published pieces with `is_featured = true`, newest first. The website shows up to three. |
| Following | Get the IDs the person follows, then load published, non-anonymous pieces with a matching `user_id`. **Always filter out anonymous pieces.** |
| Writer profile | Load the profile and its published, non-anonymous pieces. Only show writers their own anonymous pieces when they're signed in. |
| Collection | Load `collection_drafts` by `position`, then load its published pieces using the safe fields above. Keep the collection's order. |
| Saved | Load the person's bookmarks, newest first, then fetch those pieces using the safe fields. Skip any that are no longer published. |
| Top | The website loads all the pieces, then sorts them by likes. For a paged list, add a database view or function that sorts them first. Sorting one page at a time gives the wrong order. |
| Search | The website loads everything and searches titles, types and writer names, plus writer bios. For the app, search in the database. Writer-name matches must exclude anonymous pieces. |

Tag filters in the example must match capitals exactly. The website ignores capitals when filtering the journal.

Supabase limits how many rows one request returns, often to 1,000. Load longer lists in pages.

## 5. Keep anonymous writers anonymous

**At the moment, anonymity only hides the writer's name on screen.** Several website requests read `user_id` for anonymous pieces, including requests made without signing in. The article page also sends every field to the browser, including `user_id`. Someone could match that ID to a public profile. The same page can include old review feedback.

On Explore, searching for a writer's name can also bring up their anonymous pieces. The result hides their name, but the match itself gives them away.

Changing the app alone can't fix this, because anyone with the public key can make the same request. A safer setup would be:

1. Create a public database view or function for published pieces. It should return only safe fields and leave out the writer's ID when `is_anonymous` is true. Don't include `feedback`.
2. Switch the website and app to it, including search, collections and the sitemap. Plan how likes and writer details will load too.
3. Stop the public and other writers reading published rows directly from `drafts`. Writers still need access to their own pieces, and admins still need access for reviews.
4. Test signed out, as another writer, as the author and as an admin.

A view can bypass RLS depending on how it's set up, so review its permissions carefully. Do these steps in order. Restricting `drafts` first would break the website.

Comments aren't anonymous. If a writer comments on their own anonymous piece, their profile name appears. Warn them before they comment.

## 6. Write and submit a piece

### How publishing works

```text
draft ──writer submits──> submitted ──admin approves──> published
                              │
                              └──admin returns it──> rejected
                                                        │
                              submitted <──edit and resubmit
```

| Status | What the app should do |
|---|---|
| `draft` | Let the writer edit, submit or delete it. |
| `submitted` | Show "Pending Review" and make it read-only. The website also turns off Delete. |
| `rejected` | Show `feedback`, then let the writer edit and resubmit or delete it. |
| `published` | Make it read-only in the first version. Link to the public piece. |

**Published pieces need extra care.** The website opens them in the same editor. It autosaves after two seconds, even if nothing changed, so edits go live without review. If the writer presses Publish again, the piece becomes `submitted` and leaves the public site until it's approved. Approval gives it a new publication date.

The status rules above are mainly enforced by the website's screens. The migrations don't stop a writer editing a submitted piece or publishing their own. **Check** the live update rules. If they allow either, add database checks that limit which status and field changes writers can make. Admin approvals must still work. Check new rows too, so nobody can create a piece that's already published.

### Save, then submit

**Create the piece first, then change its status to `submitted`.** Admin emails and the submission limit only run when an existing piece is updated. Creating one as `submitted` skips both.

```ts
// lib/writing.ts
import { supabase } from "./supabase";
import type { PieceType } from "./pieces";

export type PieceInput = {
  title: string;
  content: string; // HTML
  type: PieceType;
  tags: string[];
  is_anonymous: boolean;
  cover_image_url: string | null;
};

async function requireUser() {
  const { data, error } = await supabase.auth.getUser();
  if (error) throw error;
  if (!data.user) throw new Error("Please sign in.");
  return data.user;
}

export async function getMyPieces() {
  const user = await requireUser();
  const { data, error } = await supabase
    .from("drafts")
    .select("id, title, type, status, feedback, created_at, updated_at")
    .eq("user_id", user.id)
    .order("created_at", { ascending: false });
  if (error) throw error;
  return data;
}

// Load the full piece before opening it in the editor.
export async function getMyPiece(id: number) {
  const user = await requireUser();
  const { data, error } = await supabase
    .from("drafts")
    .select(
      "id, title, content, type, tags, is_anonymous, cover_image_url, status, feedback"
    )
    .eq("id", id)
    .eq("user_id", user.id)
    .maybeSingle();
  if (error) throw error;
  return data;
}

export async function savePiece(
  input: PieceInput,
  id?: number
): Promise<number> {
  const user = await requireUser();
  const tags = input.tags.map((tag) => tag.trim()).filter(Boolean);

  if (id === undefined) {
    // Leave out status so the database uses its default.
    const { data, error } = await supabase
      .from("drafts")
      .insert({ ...input, tags, user_id: user.id })
      .select("id")
      .single();
    if (error) throw error;
    return data.id;
  }

  const { data, error } = await supabase
    .from("drafts")
    .update({ ...input, tags, updated_at: new Date().toISOString() })
    .eq("id", id)
    .eq("user_id", user.id)
    .in("status", ["draft", "rejected"])
    .select("id")
    .maybeSingle();
  if (error) throw error;
  if (!data) throw new Error("This piece can't be edited.");
  return data.id;
}

export async function submitPiece(input: PieceInput, id?: number) {
  if (!input.title.trim() && !input.content.trim()) {
    throw new Error("Write something first.");
  }

  const savedId = await savePiece(input, id);
  try {
    const user = await requireUser();
    const { data, error } = await supabase
      .from("drafts")
      .update({
        status: "submitted",
        submitted_at: new Date().toISOString(),
      })
      .eq("id", savedId)
      .eq("user_id", user.id)
      .in("status", ["draft", "rejected"])
      .select("id")
      .maybeSingle();
    if (error) throw error;
    if (!data) throw new Error("This piece couldn't be submitted.");
    return { id: savedId, submitted: true as const };
  } catch (error) {
    // Keep this ID so trying again doesn't create another piece.
    return { id: savedId, submitted: false as const, error };
  }
}
```

After each save or submission, keep the returned ID. If `submitted` is `false`, show the error and use that ID when the person tries again.

RLS can block an update without returning an error. The examples request the updated row and treat an empty result as a failure. Do the same when deleting a piece.

An empty Tiptap editor can return `<p></p>`, so also check its visible text before submitting.

### Autosave

The website saves two seconds after the last change. In the app:

- Run one save at a time. If someone types during the first save, wait for its ID. Otherwise, you could create a duplicate.
- Before submitting, cancel the autosave timer and wait for any current save to finish.
- Keep a copy on the phone until the save succeeds, and show when it fails. Keep each account's copies separate.
- The website and app don't check for newer changes, so the last save wins. Before letting people edit on both, compare the loaded `updated_at` with the current one when saving, and warn if they differ. Ideally, the database should update `updated_at` itself.

### Choose an editor

To keep formatting intact, use Tiptap in a WebView with the website's extensions: StarterKit, Underline and TextAlign. Match the toolbar too, including ﷺ and ﷻ. Keep this editor separate from the WebView for published pieces, where JavaScript should be off. Clean saved HTML before loading it.

A plain text box is simpler, but **only use it for pieces created with it**. Opening a formatted piece in one could erase its formatting. Convert plain text to HTML before saving:

```ts
// lib/text.ts
export function plainTextToHtml(text: string) {
  return text
    .replace(/\r\n?/g, "\n")
    .split("\n")
    .map((line) => {
      const safe = line
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;");
      return `<p>${safe}</p>`;
    })
    .join("");
}
```

### Submission limits

- The database blocks a submission if the writer already has five pending pieces submitted in the past 10 minutes.
- The Change Within competition is closed, so pieces tagged `Change Within` can't be newly submitted or resubmitted. The check ignores capitals and extra spaces at either end. Show the database error, which explains how to submit the piece as a regular poem.
- Published entries are normal pieces with that tag. Leave competition entry out of the app, and link to the website's winner page if needed. The winner's name is shown there with permission, but the poem itself is still anonymous. Don't use that name elsewhere in the app. Rules are in [`competition.ts`](../lib/competition.ts).

### Add a cover or profile photo

The website stores both in the public `avatars` bucket:

- **Cover:** `<user ID>/cover-<time>`
- **Profile photo:** `<user ID>/avatar-<time>`

```ts
// lib/images.ts
import { supabase } from "./supabase";

export async function uploadImage(
  localUri: string,
  mimeType: string,
  kind: "cover" | "avatar"
) {
  const { data: auth, error: authError } = await supabase.auth.getUser();
  if (authError) throw authError;
  if (!auth.user) throw new Error("Please sign in.");
  if (!mimeType.startsWith("image/")) throw new Error("Choose an image.");

  const file = await fetch(localUri).then((res) => res.arrayBuffer());
  if (file.byteLength > 5 * 1024 * 1024) {
    throw new Error("Choose an image smaller than 5MB.");
  }

  const path = `${auth.user.id}/${kind}-${Date.now()}`;
  const { error } = await supabase.storage.from("avatars").upload(path, file, {
    cacheControl: "3600",
    contentType: mimeType,
    upsert: false,
  });
  if (error) throw error;

  return supabase.storage.from("avatars").getPublicUrl(path).data.publicUrl;
}
```

Save the returned URL in `cover_image_url` or `avatar_url`. Test this with your image picker on both iPhone and Android, and convert formats such as HEIC that some devices can't show. Removing an image from a piece or profile doesn't delete its file.

**These covers can identify anonymous writers**, because the image URL contains their account ID. Don't offer cover uploads for anonymous pieces until this is fixed. If a writer makes a piece anonymous, remove its cover before submitting. The fix needs storage paths that don't include the account ID, plus matching upload rules. Existing anonymous covers need moving too, including deleting the old files.

**Check** who can upload and replace files, and which file types and sizes the bucket allows. Checks in the app aren't enough on their own.

## 7. Accounts and profiles

| Action | Supabase call |
|---|---|
| Sign up | `auth.signUp({ email, password })`. The website requires at least six characters. |
| Sign in | `auth.signInWithPassword({ email, password })` |
| Restore a session when the app opens | `auth.getSession()` |
| React to sign-in changes | `auth.onAuthStateChange(...)` |
| Sign out | `auth.signOut({ scope: "local" })`. This signs out only this device. The website's `signOut()` signs out every device. |

After sign-up, check whether you received a session. If you did, continue to profile setup. If not, ask the person to check their email. Code comments say email confirmation is off, but **Check** the live setting. If it's on, test where the email link opens.

A new account may not have a profile. The website's profile form only updates an existing one, so it can appear to save without doing anything. Opening the dashboard creates the missing profile. In the app, make sure it exists first:

```ts
// lib/profile.ts
import { supabase } from "./supabase";

export async function saveProfile(displayName: string, bio: string) {
  const name = displayName.trim();
  if (!name) throw new Error("Enter your name.");

  const { data: auth, error: authError } = await supabase.auth.getUser();
  if (authError) throw authError;
  if (!auth.user) throw new Error("Please sign in.");
  const id = auth.user.id;

  const { data: existing, error: readError } = await supabase
    .from("profiles")
    .select("id")
    .eq("id", id)
    .maybeSingle();
  if (readError) throw readError;

  if (!existing) {
    const { error } = await supabase.from("profiles").insert({ id });
    // 23505 means another request has just created it.
    if (error && error.code !== "23505") throw error;
  }

  const { data, error } = await supabase
    .from("profiles")
    .update({ display_name: name, bio: bio.trim() || null })
    .eq("id", id)
    .select("id, display_name, bio, avatar_url")
    .single();
  if (error) throw error;
  return data;
}
```

Send people without a `display_name` to profile setup. `digest_subscribed` controls the daily email and is on by default when a profile is created.

### Password resets

For the first version, open `https://qalam.ie/forgot-password` in the phone's browser. People need to open the email link in that same browser. After changing their password, they can return to the app and sign in.

**Don't request a reset in the app and send people to the website to finish it.** The website expects a PKCE link, while the app setup above creates an implicit link, so the website would reject it. Even if the app used PKCE, the website wouldn't have the code saved on the phone. To handle resets fully in the app, build the whole process there, including a link that opens the app, and add that link to Supabase's allowed redirect URLs.

## 8. Likes, comments and notifications

| Action | Database change |
|---|---|
| Like or unlike | Insert `{ draft_id, user_id }` into `likes`, or delete the row matching both. |
| Save or unsave | Do the same in `bookmarks`. |
| Follow or unfollow | Insert `{ follower_id, following_id }` into `follows`, or delete the row matching both. |
| Comment | Insert `{ draft_id, user_id, content }` into `comments`. |
| Reply | Do the same, with `parent_id` set to the top-level comment. |
| Delete a comment | Delete it by `id`. Its replies are deleted too. |

Always use the signed-in person's ID. Show comments oldest first, as plain text. Replies go one level deep, but only the website enforces this. The database also doesn't check that a reply and its parent belong to the same piece, so the app should. After five comments in 60 seconds, including replies, the database returns an error you can show.

Likes, comments and follows create notifications automatically. Similar activity is grouped until the person reads it. People aren't notified when they like or comment on their own piece. **Don't add notifications from the app.**

```ts
// lib/notifications.ts
import { supabase } from "./supabase";

export async function getNotifications() {
  const { data, error } = await supabase
    .from("notifications")
    .select(
      "id, type, draft_id, actor_id, actor_count, created_at, updated_at, read_at"
    )
    .order("updated_at", { ascending: false })
    .limit(20);
  if (error) throw error;
  return data;
}

export async function markRead(ids: number[]) {
  if (ids.length === 0) return;
  const { error } = await supabase
    .from("notifications")
    .update({ read_at: new Date().toISOString() })
    .in("id", ids);
  if (error) throw error;
}
```

Load names from `profiles` and piece titles from `drafts`. For review notifications, use "The Qalam team" instead of looking up the admin in `actor_id`.

| Type | Meaning | Open |
|---|---|---|
| `like` | Someone liked a piece | The piece |
| `comment` | Someone commented or replied on the person's piece | The piece |
| `follow` | Someone followed the person | Their dashboard |
| `published` | A piece was approved | The published piece |
| `returned` | A piece needs changes | The editor, with feedback |

If the piece is no longer available, open the dashboard instead. Replying to someone's comment only notifies the piece's writer, not the person who commented.

The website checks for notifications every 30 seconds. In the app, check when it opens or returns to the foreground, and when someone pulls to refresh. Push notifications don't exist yet. They would need stored device tokens and a server to send them.

## 9. Emails, feedback and admin tools

The website handles these jobs:

| Route | What starts it | Can the app call it? |
|---|---|---|
| `/api/notify-submission` | A Supabase webhook, when an existing piece becomes `submitted` | No. The app's submission should trigger it automatically. |
| `/api/send-digest` | A scheduled job at 21:00 UTC each day | No. It needs a server secret. |
| `/api/unsubscribe` | The signed link in a digest email | Not needed. People open it from the email. |
| `/api/feedback` | The website's feedback form | Not yet. It needs the website's sign-in cookie. |
| `/api/notify-review` | The website's admin review page | Not yet. It needs an admin's website sign-in cookie. |

The submission webhook is set up in Supabase, not in a migration. **Check** that it's active.

**Keep admin reviews on the website for now.** The review functions (`publish_draft` and `reject_draft`) also work from an app, and create the in-app notification. But the website sends the writer's email separately, so reviews in the app wouldn't email them.

To send feedback from the app, update `/api/feedback` to accept the person's Supabase access token as `Authorization: Bearer <token>`. The server must check the token with Supabase, and never trust a user ID sent by the app. If the app runs in a browser on another domain, that domain also needs permission to call the route (CORS). Until then, link to the website's contact page.

Admin emails are listed in both [`lib/admin.ts`](../lib/admin.ts) and the database function `is_admin_email`. Keep both lists the same. The app's copy can only decide what to show, so the database must still check permission.

## 10. Suggested build order

1. **Check the live database**, then fix anonymity and any way to skip review.
2. **Build reading:** journal, filters, piece pages, writers and collections. Test blank lines, stanzas and Arabic.
3. **Add accounts:** sign-up, sign-in, saved sessions and profile setup.
4. **Add activity:** likes, bookmarks, follows, comments and notifications.
5. **Add writing:** your pieces, drafts, autosave, covers and submissions.
6. **Prepare for release:** error messages, poor connections, accessibility, shared links and store requirements.

Use `https://qalam.ie/journal/<id>` when sharing pieces. To open these links in the app, set up universal links on iPhone and app links on Android.

**Plan store requirements early.** Apple and Google require apps with account creation to let people request account deletion in the app. Google also requires a web link for this. Qalam currently handles deletion by email. Both stores also expect ways to report and block in apps where people post content, and the current website has neither. Read the latest store rules before submitting.

### Tests before launch

Use a separate test Supabase project with the same structure and rules. Don't create test submissions in the live project, because they could email the admins. The test project's emails, webhooks and scheduled jobs mustn't point to the live website.

- [ ] A signed-out reader sees only published pieces.
- [ ] A signed-in writer's drafts never appear in public lists.
- [ ] Neither the app nor a direct public request reveals who wrote an anonymous piece. Check IDs, image URLs, search and feedback.
- [ ] One writer can't read or change another writer's drafts.
- [ ] A writer can't publish a piece themselves, whether creating or updating it, or bypass the editing rules.
- [ ] Creating, autosaving and submitting a piece makes one piece and sends one admin email.
- [ ] If submission fails, trying again uses the same piece.
- [ ] A returned piece shows its feedback and can be resubmitted.
- [ ] A new account can finish profile setup and stays signed in after the app restarts.
- [ ] Repeated taps don't create duplicate pieces, likes or comments.
- [ ] Formatting, blank lines and Arabic look right in pieces from both the app and website.
- [ ] Unsafe HTML and links don't run or open.

## 11. Check the live database

Run these in Supabase's SQL Editor. They only read data.

```sql
-- Columns, types and defaults
select table_name, column_name, data_type, udt_name, is_nullable, column_default
from information_schema.columns
where table_schema = 'public'
order by table_name, ordinal_position;

-- Is RLS on for each table?
select n.nspname as schema_name, c.relname as table_name,
       c.relrowsecurity as rls_enabled
from pg_class c
join pg_namespace n on n.oid = c.relnamespace
where c.relkind in ('r', 'p')
  and (n.nspname = 'public'
       or (n.nspname = 'storage' and c.relname = 'objects'))
order by n.nspname, c.relname;

-- Who can read or change each row?
select schemaname, tablename, policyname, permissive, roles, cmd, qual, with_check
from pg_policies
where schemaname in ('public', 'storage')
order by schemaname, tablename, policyname;

-- Which columns can signed-out and signed-in people use?
select grantee, table_name, column_name, privilege_type
from information_schema.column_privileges
where table_schema = 'public'
  and table_name in ('drafts', 'profiles')
  and grantee in ('anon', 'authenticated', 'PUBLIC')
order by table_name, column_name, grantee, privilege_type;

-- Which database actions run automatically?
-- Webhook triggers can include secrets, so this doesn't show their full setup.
select event_object_table, trigger_name, action_timing, event_manipulation
from information_schema.triggers
where event_object_schema = 'public'
order by event_object_table, trigger_name;

-- Image storage settings
select id, public, file_size_limit, allowed_mime_types
from storage.buckets;
```

Confirm these points:

- RLS is on for every `public` table the app uses and for `storage.objects`.
- `drafts.status` defaults to `draft`.
- `drafts` rules don't let writers publish their own pieces or make other blocked changes. Check both `INSERT` and `UPDATE`, and any triggers that limit changes.
- `profiles` only lets people create and edit their own profile. Check whether everyone can read `digest_subscribed`.
- `avatars` only lets people upload to their own folder, and limits file types and sizes. If storage paths change for anonymous covers, update these rules too.
- The submission webhook is active. Check its details in the Supabase dashboard, but don't share its secret.

Also check the email confirmation and redirect settings under Authentication. Once everything is confirmed, save the full database structure and rules as a migration, without any secrets. The app and website can then be tested against the same setup.

## 12. Where to look in the code

| To understand | Open |
|---|---|
| Journal lists | [`JournalContent.tsx`](../app/journal/JournalContent.tsx) |
| Piece page, likes and comments | [`page.tsx`](../app/journal/[id]/page.tsx) and [`ArticleView.tsx`](../app/journal/[id]/ArticleView.tsx) |
| Writing, covers and submissions | [`EditorContent.tsx`](../app/editor/EditorContent.tsx) |
| Text formatting | [`RichTextEditor.tsx`](../components/RichTextEditor.tsx) and [`EditorToolbar.tsx`](../components/EditorToolbar.tsx) |
| Writer's dashboard and profile | [`dashboard/page.tsx`](../app/dashboard/page.tsx) |
| Explore search | [`explore/page.tsx`](../app/explore/page.tsx) |
| Notifications | [`NotificationBell.tsx`](../components/NotificationBell.tsx) |
| Admin reviews | [`admin/review/[id]/page.tsx`](../app/admin/review/[id]/page.tsx) |
| Server routes | [`app/api`](../app/api) |
| Database changes | [`supabase/migrations`](../supabase/migrations) |

**Don't copy these website behaviours:** `select("*")` on public screens, loading every piece to search or sort, showing HTML without cleaning it, or autosaving published pieces. Homepage genre links also don't filter the journal. They add `?genre=`, but the journal only reads `?tag=`. Use the `type` filter from section 4 instead.
