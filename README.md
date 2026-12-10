# UNIXX

UNIXX — social posts, profiles, follows, comments, reposts, direct messages, and LASOUVE AI.

**Made by Univox.**

## Frontend

`index.html` is the current web frontend. It connects to the existing Supabase project for authentication and social data.

## Deployment

Cloudflare Pages should serve the repository root with no build command and `/` as the output directory. The GitHub repository is `premoji67-ctrl/Unixx`.

Do not commit Supabase service-role credentials or AI provider secrets. Keep provider secrets in Supabase Edge Function Secrets.
