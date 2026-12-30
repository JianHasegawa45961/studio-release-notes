# Release notes with Studio: draft, review, verify

<!-- adc-guide-date=2026-12-30 -->

Your GitHub release is tagged. Now you need a technical post for Juejin and a draft for your WeChat Official Account. Work from the same changelog, review each destination's formatting, then verify the results separately. A successful connector response is not proof that readers can see the post.

This walkthrough is adapted from Ace Data Cloud's [Studio publishing case study](https://platform.acedata.cloud/blog/acedatacloud-studio-content-creation-multi-platform-publishing?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=studio_release_notes_readme_source_blog), which reports a public Juejin post and a WeChat draft. It does not establish that the Blogger version went live. The local example below uses mock receipts and makes no API calls.

## 1. Pin the facts to a release

You need access to the release tag and its changelog, plus an Ace Data Cloud Studio workspace if you want to try the live steps. Connect only the destination accounts you administer through the [Studio connector settings](https://studio.acedata.cloud/console/connectors?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=studio_release_notes_readme_product). Check the account in each connector before submitting. Don't paste login secrets into a prompt. Check which actions the connectors support on your accounts before planning a draft or a submission.

In [Studio](https://studio.acedata.cloud/chatgpt/conversations?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=studio_release_notes_readme_studio), start with a prompt like this. Replace the placeholders with links to your project and to the changelog at the release tag, not the moving default branch.

```text
Use <release URL> and <tag-pinned CHANGELOG URL> for the facts.
Draft a technical release article: why the change matters, how to try
one new feature, and what existing users need to do before upgrading.
Cite the changelog beside each feature claim; flag anything unverified.
Return Juejin and WeChat copy for review. Do not submit or publish.
```

Expect two versions of the same release story. Run the installation or migration example yourself against the tagged version. If you add illustrations, verify that they load in each destination's preview and that you have the rights to use them. Check code fences, heading levels, links, and captions in the destination editor, not just in the source Markdown.

## 2. Submit one destination at a time

After reviewing the copy, explicitly approve just the action you want: submit the Juejin article or save the WeChat version as a draft. If a connector cannot save a draft for that account, keep the reviewed copy locally rather than substituting a publish action. Record the destination's URL or draft reference and its reported state.

For a public post, open its URL while signed out and check the title, author, expected release version, and article body. A login page, review screen, or generic landing page is not a public article, even if it returns HTTP 200. For WeChat, inspect the saved draft in the account backend; don't count it as public.

## 3. Dry-run the receipt check locally

Run this with Python 3. The inputs are **mock** decisions, not a Studio response schema. In a live run, set `public_checked` to `True` only after the signed-out content check above.

```python
receipts = [
    {"name": "Juejin", "state": "submitted", "public_checked": True},
    {"name": "WeChat", "state": "draft", "public_checked": False},
    {"name": "Blogger", "state": "submitted", "public_checked": False},
]

for item in receipts:
    if item["state"] == "draft":
        status = "draft only"
    elif item["public_checked"]:
        status = "public verified"
    else:
        status = "not verified"
    print(f'{item["name"]}: {status}')
```

Expected output:

```text
Juejin: public verified
WeChat: draft only
Blogger: not verified
```

## When something goes wrong

| Symptom | What to do |
| --- | --- |
| A connector reports success but the URL is gated | Read the destination's review status and retry the same public URL later. Don't submit a duplicate. |
| Code or images break in the WeChat preview | Correct the saved draft in the destination editor, then preview it again before approval. |
| The wrong destination account appears | Stop before submitting and correct the connector binding or permissions. |
| A submission times out or hits a daily limit | First check whether a post or draft was created. If not, keep the approved copy and retry only when the destination allows it. |

## Sources

- Ace Data Cloud: [Publishing a Technical Article with Ace Data Cloud Studio](https://platform.acedata.cloud/blog/acedatacloud-studio-content-creation-multi-platform-publishing?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=studio_release_notes_readme_source_blog)
- Ace Data Cloud: [Connector setup guide](https://platform.acedata.cloud/blog/AceDataCloud_connect_to_all?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=studio_release_notes_readme_docs), [Studio workspace](https://studio.acedata.cloud/chatgpt/conversations?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=studio_release_notes_readme_studio), and [connector settings](https://studio.acedata.cloud/console/connectors?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=studio_release_notes_readme_product)
