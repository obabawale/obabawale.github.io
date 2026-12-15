# obabawale.github.io

Static portfolio hosted on GitHub Pages at https://olalekanbabawale.xyz.
https://obabawale.github.io redirects to the custom domain once it is configured.
The intended domain ends in `.xyz`, not `.zyz`.

## Publishing and domain configuration

1. In **Settings → Pages → Build and deployment**, select **GitHub Actions**.
   The existing `.github/workflows/static.yml` publishes the repository root,
   including `index.html`, on pushes to `main`. No build step is needed.
   A repository administrator must enable Pages in these settings before the
   workflow can deploy; `GITHUB_TOKEN` cannot enable Pages automatically.
2. Verify ownership of `olalekanbabawale.xyz` in your account's **Settings →
   Pages** before connecting it. In the repository's **Settings → Pages →
   Custom domain**, enter `olalekanbabawale.xyz` and save.
   The root `CNAME` records this domain for branch-based publishing; GitHub
   Actions publishing ignores that file, so the repository setting is required.
3. At the DNS provider, point the apex domain (`@`) to GitHub Pages using these
   four `A` records, replacing any conflicting records:

   ```text
   185.199.108.153
   185.199.109.153
   185.199.110.153
   185.199.111.153
   ```

   Alternatively, use an `ALIAS` or `ANAME` record pointing to
   `obabawale.github.io`. A valid domain registration alone does not configure
   DNS hosting. Avoid wildcard DNS records.
4. Run **Actions → Deploy static content to Pages → Run workflow** on `main`
   if a fresh deployment is needed. Once GitHub's DNS check and certificate
   provisioning complete, enable **Enforce HTTPS** in Pages settings.
   DNS propagation and certificate availability can take up to 24 hours.

Verify that https://olalekanbabawale.xyz loads the portfolio and that
https://obabawale.github.io redirects to it. If deployment succeeds but either
address still returns a 404, check the Pages source, custom-domain setting, and
DNS records above; those settings cannot be applied by changing site files.

See [GitHub's custom-domain configuration guide](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).