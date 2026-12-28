# Writing a post

One post is one directory: `content/posts/<slug>/index.md`. The directory name
is the URL - `content/posts/ethereum-event-object` is served at
`https://jungho.dev/blog/ethereum-event-object`. Slugs are lowercase
kebab-case and must not change after publishing; changing one breaks every
link to the post.

A few names are taken by the blog's own pages and are rejected as slugs:
`en` (the English list at `/blog/en`), `tags`, `archive`, `rss`, `index` and
`404` (the page shown for a missing address).

Images live next to the post and are referenced relatively:

    content/posts/my-post/
      index.md
      cover.webp
      diagram.webp

    ![구조도](./diagram.webp)

## Frontmatter

| Key       | Required | Rule                                                                               |
| --------- | -------- | ----------------------------------------------------------------------------------- |
| `title`   | yes      | Do **not** repeat it as `# ` in the body                                           |
| `date`    | yes      | `YYYY-MM-DD`, written by hand. Editing a post never reorders the list              |
| `updated` | no       | `YYYY-MM-DD`. Shown as "수정: …"; does not affect ordering                         |
| `summary` | yes      | One sentence. Used on the list page, in `<meta description>`, and in link previews |
| `category` | yes     | One of `ai`, `blockchain`, `quant`, `dev`. The filter over the list. A new value also needs `packages/blog-site/src/lib/categories.ts` in kyle-server |
| `tags`    | yes      | Lowercase kebab-case array. `[]` is allowed. Specific names a reader would search for; the list shows them only when a search finds them |
| `cover`   | yes, except in a draft or an archived post | `./cover.webp`. The file must exist. 1200x630, the size link previews use. The list shows it 240px wide, so keep its words few and large |
| `draft`   | no       | `true` hides it from the published site                                            |
| `lang`    | no       | `ko` (default) or `en`. Decides the list: `ko` posts are at `/blog`, `en` posts at `/blog/en` |
| `archived` | no      | `true` takes the post off the list, tags, RSS and sitemap and serves it at `/blog/archive/<slug>` |
| `supersededBy` | no  | Slug of the post that replaces an archived one. Linked from the archived copy        |

Example:

    ---
    title: 이더리움 이벤트 객체
    date: 2023-12-01
    summary: ethers.js 이벤트 페이로드 구조를 해부합니다.
    category: blockchain
    tags: [ethereum, ethers]
    cover: ./cover.webp
    lang: ko
    ---

## Archiving a post

Archive a post instead of deleting it when it is a test post or a newer post
replaces it. Add `archived: true` (and `supersededBy: <new-slug>` when a newer
post exists). The post is then:

- served unchanged at `https://jungho.dev/blog/archive/<slug>`, with a notice
  above the body and a `noindex` robots tag;
- gone from `/blog`, the tag pages, `rss.xml`, `index.json` and the sitemap;
- still reachable at its old address, which now forwards to the archive copy,
  so links already shared keep working.

Do not change the slug or the body of an archived post. A rewrite is a new
post with its own slug, for example `chain-communicator-v2`.

## Publishing

`git commit` runs `yarn run validate`, which fails on a bad slug, a missing
key, a malformed date, an uppercase tag, a missing category or cover, or an `# ` in
the body. After `git push`, the site's cron picks the change up within ten
minutes, rebuilds, and swaps the output in. No deploy is needed.

If a post does not appear, the build rejected it. The previous version of the
site stays up on purpose. Check the pod logs for the astro build output.

## Tooling

Everything in `scripts/` and `__tests__/` is TypeScript, run directly by node
(>= 22.18), which strips the annotations at load. Nothing is compiled, so no
build step stands between an edit and a run.

    yarn validate    # the same check the pre-commit hook runs
    yarn test        # node --test over __tests__/*.test.ts
    yarn typecheck   # tsc --noEmit; node strips types, it never checks them

`yarn typecheck` is not called `check`: yarn 1 has a builtin of that name and
would run its own dependency-tree check instead of the script.

Because node only strips types, `tsconfig.json` sets `erasableSyntaxOnly` so
tsc rejects syntax that would need a real transform (enums, namespaces,
parameter properties) rather than letting it reach node and fail there.
