<!--
  Kaptra GitHub profile README (assets in ./assets/)
  Paste as: .github/profile/README.md (public repo named `.github`, works for both Organization and Personal accounts)
-->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/kaptra-banner-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/kaptra-banner-light.png" />
    <img width="2172" height="724" alt="Kaptra" src="./assets/kaptra-banner-light.png" />
  </picture>
</p>

<p align="center">
  Captcha, solved · one line to integrate
</p>

<p align="center">
  Fast, accurate, built for scale.
</p>

<p align="center">
  A captcha recognition API for developers, designed for high concurrency and high-frequency automation. Usage-based. Pay for successful tasks only.
</p>

<p align="center">
  <a href="https://dashboard.kaptra.ai/register?lang=en"><strong>Get Started</strong></a>
  ·
  <a href="https://kaptra.ai/docs">Documentation</a>
  ·
  <a href="https://dashboard.kaptra.ai/login?lang=en">Dashboard</a>
  ·
  <a href="https://kaptra.ai/#pricing">Pricing</a>
</p>

## Task Types

Ten public task types. Token types typically resolve under 3s (P50). Failed and timed-out tasks cost 0.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>ImageToText <code>ImageToTextTask</code></h3>
      <p>OCR a single image into text.</p>
      <p><a href="https://kaptra.ai/docs/task-types/image-to-text"><strong>Explore ImageToText →</strong></a></p>
    </td>
    <td width="50%" valign="top">
      <h3>reCAPTCHA v2 <code>ReCaptchaV2Task</code></h3>
      <p>Token-based solving for standard, invisible, and enterprise reCAPTCHA v2 flows.</p>
      <p><a href="https://kaptra.ai/docs/task-types/recaptcha-v2"><strong>Explore reCAPTCHA v2 →</strong></a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>reCAPTCHA v3 <code>ReCaptchaV3Task</code></h3>
      <p>Score-based token solving for reCAPTCHA v3 and enterprise workflows.</p>
      <p><a href="https://kaptra.ai/docs/task-types/recaptcha-v3"><strong>Explore reCAPTCHA v3 →</strong></a></p>
    </td>
    <td width="50%" valign="top">
      <h3>Cloudflare Turnstile <code>AntiTurnstileTask</code></h3>
      <p>Automated Turnstile token solving, proxyless or with proxy.</p>
      <p><a href="https://kaptra.ai/docs/task-types/anti-turnstile"><strong>Explore Turnstile →</strong></a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Cloudflare Challenge <code>AntiCloudflareTask</code></h3>
      <p>5-second challenge workflows returning clearance cookies.</p>
      <p><a href="https://kaptra.ai/docs/task-types/anti-cloudflare"><strong>Explore Cloudflare Challenge →</strong></a></p>
    </td>
    <td width="50%" valign="top">
      <h3>AWS WAF <code>AntiAwsWafTask</code></h3>
      <p>Passes the AWS WAF challenge synchronously and returns an <code>aws-waf-token</code>.</p>
      <p><a href="https://kaptra.ai/docs/task-types/anti-aws-waf"><strong>Explore AWS WAF →</strong></a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>AWS WAF Classification <code>AwsWafClassification</code></h3>
      <p>Recognizes AWS WAF image grids and returns the tile coordinates to click.</p>
      <p><a href="https://kaptra.ai/docs/task-types/aws-waf-classification"><strong>Explore AWS WAF Classification →</strong></a></p>
    </td>
    <td width="50%" valign="top">
      <h3>DataDome <code>AntiDataDomeTask</code></h3>
      <p>Hardened protection bypass returning a valid <code>datadome</code> cookie.</p>
      <p><a href="https://kaptra.ai/docs/task-types/anti-datadome"><strong>Explore DataDome →</strong></a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Akamai Sensor Relay <code>AntiAkamaiSensorRelayTask</code></h3>
      <p>Computes Akamai <code>sensor_data</code> across relay steps for your own client session.</p>
      <p><a href="https://kaptra.ai/docs/task-types/anti-akamai-sensor-relay"><strong>Explore Akamai Sensor Relay →</strong></a></p>
    </td>
    <td width="50%" valign="top">
      <h3>BotDeflector <code>AntiBotdeflectorTask</code></h3>
      <p>Passes Queue-it BotDeflector challenges and returns a verification token.</p>
      <p><a href="https://kaptra.ai/docs/task-types/anti-botdeflector"><strong>Explore BotDeflector →</strong></a></p>
    </td>
  </tr>
</table>

Custom / in-house types: contact first. Same success-based billing after a lawful-scope check.

## Explore Kaptra

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>⚡ API</h3>
      <p><code>createTask</code> → poll <code>getTaskResult</code> → read <code>solution</code>. CapSolver-compatible endpoints at <code>https://api.kaptra.ai</code>.</p>
      <p><a href="https://kaptra.ai/docs/api-reference"><strong>Read API docs →</strong></a></p>
    </td>
    <td width="33%" valign="top">
      <h3>💳 Billing</h3>
      <p>Billed per successful task, prices in the open. No monthly fee, no minimum. Top-up credit never expires. Failures are free.</p>
      <p><a href="https://kaptra.ai/#pricing"><strong>See pricing →</strong></a></p>
    </td>
    <td width="33%" valign="top">
      <h3>📚 Documentation</h3>
      <p>Task types, request fields, polling, and the error dictionary.</p>
      <p><a href="https://kaptra.ai/docs"><strong>Browse documentation →</strong></a></p>
    </td>
  </tr>
</table>

## Four steps to your first result

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/kaptra-workflow-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/kaptra-workflow-light.png" />
    <img width="2172" height="440" alt="Four steps to your first Kaptra result" src="./assets/kaptra-workflow-light.png" />
  </picture>
</p>

1. **Get an API key.** Create it in the [console](https://dashboard.kaptra.ai/register?lang=en) and keep it in a server-side environment variable.
2. **createTask.** Send a POST request to `https://api.kaptra.ai/createTask` with the task `type` and site or image parameters. Synchronous types such as `AntiAwsWafTask` return `solution` immediately.
3. **getTaskResult.** For async tasks, poll every 1–2 seconds (up to 120 times) or pass `callbackUrl`. Read `solution` once `status` is `ready`.
4. **Errors and retries.** Failures are free. Back off according to `errorCode` (`ERROR_RATE_LIMIT`, `CAPTCHA_NOT_READY`, and the rest of the [error dictionary](https://kaptra.ai/docs/error-codes/error-dictionary)).

## Why Kaptra

- **Pay only for successes.** Failures and timeouts are free.
- **$10 to try.** No credit card required, no monthly fee, no minimum spend.
- **Credit does not expire.** Prepaid ledger, not a calendar package.
- **Drop-in protocol.** CapSolver-compatible `createTask`, `getTaskResult`, and `getBalance` schema at `https://api.kaptra.ai`.
- **Public per-task rates.** Transparent per-1k pricing with no hidden tiers.
- **High concurrency.** Built for burst workloads; token tasks typically resolve under 3s (P50).
- **Tickets on Discord.** Private 1:1 channels with engineers online.

## Resources

- [Documentation](https://kaptra.ai/docs)
- [API Reference](https://kaptra.ai/docs/api-reference)
- [Create Task](https://kaptra.ai/docs/api-reference/create-task)
- [Get Task Result](https://kaptra.ai/docs/api-reference/get-task-result)
- [Get Balance](https://kaptra.ai/docs/api-reference/get-balance)
- [Task Types](https://kaptra.ai/docs/task-types)
- [Error Dictionary](https://kaptra.ai/docs/error-codes/error-dictionary)
- [OpenAPI Spec](https://kaptra.ai/openapi.json)

## Intended use

The core scenarios of authorised automation:

1. Continuous data collection
2. E-commerce pricing and tracking
3. SEO and SERP data
4. Public social media monitoring
5. Web testing and QA automation
6. Competitor and market research

Zero tolerance for fraud, credential stuffing, or scraping protected data.

## Quick Links & Community

<p>
  <a href="https://dashboard.kaptra.ai/register?lang=en"><img src="https://img.shields.io/badge/Get_Started-FF5500?style=for-the-badge" alt="Get Started" /></a>
  <a href="https://kaptra.ai/docs"><img src="https://img.shields.io/badge/Documentation-0F172A?style=for-the-badge" alt="Documentation" /></a>
  <a href="https://dashboard.kaptra.ai/login?lang=en"><img src="https://img.shields.io/badge/Dashboard-1E293B?style=for-the-badge" alt="Dashboard" /></a>
  <a href="https://discord.gg/3QYZgpDWYX"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
</p>

## Contact Kaptra

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>💬 Discord tickets</h3>
      <p>Product, account, and technical support.</p>
      <p><a href="https://discord.gg/3QYZgpDWYX"><strong>Open Discord to submit a ticket →</strong></a></p>
    </td>
    <td width="33%" valign="top">
      <h3>🖥️ Dashboard</h3>
      <p>API keys and prepaid credit.</p>
      <p><a href="https://dashboard.kaptra.ai/register?lang=en"><strong>Open the dashboard →</strong></a></p>
    </td>
    <td width="33%" valign="top">
      <h3>📖 Docs</h3>
      <p>Integration guides and the live task catalog.</p>
      <p><a href="https://kaptra.ai/docs"><strong>Open the integration docs →</strong></a></p>
    </td>
  </tr>
</table>

<p align="center">
  <a href="https://kaptra.ai"><strong>kaptra.ai →</strong></a>
</p>
