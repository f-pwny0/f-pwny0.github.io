# Local Chirpy preview

This is the official [Chirpy Starter](https://github.com/cotes2020/chirpy-starter), kept local until a separate GitHub identity is chosen. The title `Chirpy Preview` and local Git author `Local Draft <local-draft@invalid.invalid>` are temporary. No publishing remote is configured.

Ruby 3.4 is installed with Homebrew. In this folder, run:

```sh
export PATH="/opt/homebrew/opt/ruby@3.4/bin:/opt/homebrew/lib/ruby/gems/3.4.0/bin:$PATH"
export BUNDLE_PATH=vendor/bundle
bundle install
git submodule update --init assets/lib
bundle exec jekyll serve --drafts
```

Open <http://127.0.0.1:4000/>. The sample post is in `_drafts/markdown-preview.md` and does not enter a normal production build.

Before publishing, choose the new GitHub identity, replace the temporary title and author in `_config.yml`, set `url`, review the Pages workflow, and inspect all post images and metadata. The repository has no publishing remote now.
