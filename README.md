Surprisingly, it looks like deletions (unlike additions) are not signed when performed using the GitHub REST API:

https://github.com/orgs/community/discussions/180621

Alternative approaches:

* Crafting individual Git trees/blobs/commits: https://github.com/orgs/community/discussions/50055
* GraphQL: https://github.blog/changelog/2021-09-13-a-simpler-api-for-authoring-commits/
  * https://docs.github.com/en/graphql/reference/input-objects#filechanges
 
Note that the GitHub REST API for creating Trees does allow nested paths - so commands like these are valid:

```
gh api \
  --method POST \
  -H "Accept: application/vnd.github+json" \
  -H "X-GitHub-Api-Version: 2022-11-28" \
  /repos/play-git-hub-test-org/test-creating-a-pr-1764250189-826028/git/trees \
  --input - <<< '{
  "base_tree": "5fa3328d69d5dcd446577ffad5c943c2b4b6b7a8",
  "tree": [
    {
      "path": "way/down/file.rb",
      "mode": "100644",
      "type": "blob",
      "sha": "3d153da3bc4b2a54b53be36e097c17bc4b9c70f4"
    }
  ]
}'

gh api \
  --method POST \
  -H "Accept: application/vnd.github+json" \
  -H "X-GitHub-Api-Version: 2022-11-28" \
  /repos/play-git-hub-test-org/test-creating-a-pr-1764250189-826028/git/trees \
  --input - <<< '{
  "base_tree": "1991cf3f20dff4693efca70592998b149b344239",
  "tree": [
    {
      "path": "way/down/west.rb",
      "mode": "100644",
      "type": "blob",
      "sha": "3d153da3bc4b2a54b53be36e097c17bc4b9c70f4"
    }
  ]
}'
```

...after these two commands, the `way/down/` folder will have been _created_ and also contain the two files
`file.rb` & `west.rb` - so the effect is cumulative.

Note also that the GitHub Docs give an invalid example - `"mode": 100644` should be `"mode": "100644"` or you get the error:

```
"Must supply a valid tree.mode"
```
