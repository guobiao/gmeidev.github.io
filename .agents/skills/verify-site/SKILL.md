---
name: verify-site
description: >-
  Builds and smoke-tests the gmei.dev Jekyll site in a temporary output directory
  (verifying compiled SCSS, jekyll-seo-tag output, excluded files, and HTTP 200
  responses across all hosted pages) while keeping the repository clean. Use after
  editing pages, layouts, styles, assets, or _config.yml.
---

# Verify `gmei.dev` Jekyll Site

Run this workflow from the repository root (`/home/antigravity/guobiao/gmeidev.github.io`).

## Steps

1. **Build to `/tmp/gmeidev-site` without disk cache** (keeps the repo clean since there is no `.gitignore`):
   ```bash
   rm -rf /tmp/gmeidev-site
   jekyll build --destination /tmp/gmeidev-site --disable-disk-cache
   ```

2. **Check generated outputs, SEO tags, CSS compilation, and exclusions**:
   ```bash
   for f in \
     index.html \
     n1ui/index.html \
     jingxu/index.html \
     april/index.html \
     aiden/index.html \
     assets/css/style.css \
     assets/papers/Mei08.html \
     assets/papers/MeiShe06.html \
     assets/papers/MeiShe08.html; do
     test -f "/tmp/gmeidev-site/${f}" || { echo "MISSING: ${f}"; exit 1; }
   done
   grep -q 'og:title' /tmp/gmeidev-site/index.html
   ! head -n 1 /tmp/gmeidev-site/assets/css/style.css | grep -q '^---'
   test ! -e /tmp/gmeidev-site/AGENTS.md
   test ! -e /tmp/gmeidev-site/AGENTS.html
   test ! -e /tmp/gmeidev-site/.agents
   ```

3. **Smoke-test `jekyll serve` routes and clean up**:
   ```bash
   jekyll serve --host 127.0.0.1 --port 4000 --destination /tmp/gmeidev-site --disable-disk-cache >/tmp/jekyll-serve.log 2>&1 &
   SERVER_PID=$!
   trap 'kill "$SERVER_PID" 2>/dev/null || true; wait "$SERVER_PID" 2>/dev/null || true; rm -rf /tmp/gmeidev-site /tmp/jekyll-serve.log' EXIT
   for i in $(seq 1 30); do
     if curl -fsS http://127.0.0.1:4000/ >/dev/null 2>&1; then break; fi
     sleep 0.5
   done
   for path in / /n1ui/ /jingxu/ /april/ /aiden/ /assets/css/style.css /assets/papers/Mei08.html; do
     code=$(curl -s -o /dev/null -w '%{http_code}' "http://127.0.0.1:4000${path}")
     echo "${path} -> ${code}"
     test "$code" = "200"
   done
   ```

4. **Confirm no untracked build artifacts remain**:
   ```bash
   git status --short
   ```
