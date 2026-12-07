# Secret Management Guideline

## Table of Contents

[**1. Purpose & Scope**](#1-purpose--scope)

[**2. Configuration & Storage**](#2-configuration--storage)

[**3. Secret Files**](#3-secret-files)

[**4. Runtime Access**](#4-runtime-access)

- [4.1 PHP-FPM and Laravel](#41-php-fpm-and-laravel)
- [4.2 Rotation](#42-rotation)
- [4.3 Logging and Debug Output](#43-logging-and-debug-output)

[**5. Local Development**](#5-local-development)

[**6. Docker Builds & CI/CD**](#6-docker-builds--cicd)

[**7. Secret Scanning & Verification**](#7-secret-scanning--verification)

[**8. References**](#8-references)

---

## 1. Purpose & Scope

This guideline covers configuration and secrets for server-side Node.js and PHP applications on AWS and in local development.

Keep secrets out of Git, Docker build contexts and image layers, deployment artifacts, logs, browser bundles and persistent application storage. Use the designated secret store for deployments and shared development secrets. Keep any local `.env` file on the developer's workstation. See [Local Development](#5-local-development).

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

---

## 2. Configuration & Storage

| Category | Examples | Storage |
| --- | --- | --- |
| **Non-sensitive constant** | Fixed timeout, default page size | Application code |
| **Non-sensitive setting that varies by environment** | API base URL without credentials, AWS Region, secret ARN | Environment variable or SSM Parameter Store `String` |
| **Secret** | Database password, API token, JWT signing secret, private key | AWS Secrets Manager by default |

- Use **AWS Secrets Manager** for private keys, secret files and credentials that need rotation or lifecycle management.
- Use **SSM Parameter Store `SecureString`** for simple secrets that change infrequently and require no automatic rotation. The maximum value size is 4 KB for Standard and 8 KB for Advanced. See [Parameter Store tiers](https://docs.aws.amazon.com/systems-manager/latest/userguide/parameter-store-advanced-parameters.html).
- Separate secrets by application and environment. Pass the secret ARN or parameter name as non-sensitive configuration. Keep secret values out of resource names and tags.

See [AWS Secrets Manager best practices](https://docs.aws.amazon.com/secretsmanager/latest/userguide/best-practices.html) and [SSM Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html).

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

---

## 3. Secret Files

Store the **file contents** as the secret value. Preserve text encoding and line breaks, especially in PEM keys. Preserve binary files byte for byte. Keep secret values out of shell history and command output.

| Content | Storage |
| --- | --- |
| Text (`.pem`, text `.key`, `.json`) | Secrets Manager `SecretString` |
| Binary (`.p12`, `.pfx`, binary `.key`) | Secrets Manager `SecretBinary` |
| Secret value over the 64 KiB limit (65,536 bytes) | Private S3 bucket with Block Public Access and SSE-KMS. Limit read access to the object and KMS permissions to its encryption key. |

**JSON with sensitive and non-sensitive fields.** Store only the sensitive fields in the secret store. For example, keep `endpoint` in environment configuration and `private_key` in Secrets Manager. If the library needs the full JSON document, assemble it in memory at runtime. Use a JSON serializer to escape multiline values correctly.

**Upload an existing file with the AWS CLI.** Run the matching command from a directory outside the repository that holds the source file. Keep CLI debug output disabled. Use `file://` with `--secret-string` for text and `fileb://` with `--secret-binary` for exact bytes. Use the CLI or an SDK to write `SecretBinary`. The Secrets Manager console only supports `SecretString`. See [AWS CLI `create-secret`](https://docs.aws.amazon.com/cli/latest/reference/secretsmanager/create-secret.html).

```bash
aws secretsmanager create-secret --name example/dev/jwt-key --secret-string file://key.pem
aws secretsmanager create-secret --name example/dev/client-certificate --secret-binary fileb://cert.p12
```

**Use memory by default.** Pass the object, text or bytes directly to the library, including when you load the contents from S3.

**Create a temporary file only if the library requires a path**

1. Use a directory owned by the application on ephemeral storage. Prefer `tmpfs` where available. If you use `/tmp`, verify that it is ephemeral. Keep the directory outside the webroot, bind mounts and persistent volumes.
2. On Linux, create the directory with `0700` permissions and create a uniquely named file with `0600` permissions. Have the application user create and read the file. On Windows, use ACLs to restrict access to the application account.
3. Delete the file when the library finishes reading it. If the library reopens the file, delete it when the consumer shuts down or switches to a new secret. Clean up on errors as well.

**Manage S3 object versions.** Require TLS in the bucket policy with `aws:SecureTransport`. If versioning is enabled, use `NoncurrentVersionExpiration` to remove old versions after the required retention period. Replacing the current object leaves previous versions intact, so revoke a compromised credential at its source and remove the affected versions as incident response requires. See [S3 security best practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html) and [S3 Lifecycle rules](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intro-lifecycle-rules.html).

See [Secrets Manager value limits](https://docs.aws.amazon.com/secretsmanager/latest/userguide/reference_limits.html), [`GetSecretValue` response types](https://docs.aws.amazon.com/secretsmanager/latest/apireference/API_GetSecretValue.html#API_GetSecretValue_ResponseElements) and [S3 SSE-KMS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html).

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

---

## 4. Runtime Access

```text
Application IAM role
  -> AWS Secrets Manager or SSM Parameter Store (private S3 for oversized files)
  -> Fetch and validate at startup
  -> Cache in memory
  -> Node.js / PHP code or library
```

1. **Use the workload's IAM role.** Let the AWS SDK credential provider chain obtain temporary credentials from the ECS task role, EC2 instance role or equivalent.
2. **Grant only the required read permissions.** Scope `secretsmanager:GetSecretValue`, `ssm:GetParameter` or `s3:GetObject` to the application's resources. Enable decryption when reading a `SecureString`. Grant `kms:Decrypt` on the relevant key where required.
3. **Validate required secrets at startup.** Check that each value is present and in the expected format before serving traffic or processing jobs. If a read or validation check fails, keep the instance out of service and log the error without revealing secret values.
4. **Reuse secrets across requests.** Cache secrets in memory at startup in Node.js and long-running PHP workers. Limit remote reads to startup and scheduled refreshes. Keep secret values out of file-backed caches.

For simple secrets, the deployment platform can inject values from the secret store as environment variables. On ECS, direct reads use the task role. ECS-managed injection uses the task execution role and requires new tasks to pick up rotated values. See [ECS Secrets Manager injection](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html).

See [AWS SDK credential providers](https://docs.aws.amazon.com/sdkref/latest/guide/standardized-credentials.html) and [SSM `SecureString` decryption](https://docs.aws.amazon.com/systems-manager/latest/userguide/secure-string-parameter-kms-encryption.html).

### 4.1 PHP-FPM and Laravel

PHP variables set during a request are cleared when the request ends. Choose a way to make secrets available across requests.

- **ECS injection for simple secrets.** Pass only the required variables to PHP-FPM workers through the pool configuration if `clear_env` is enabled. For example, use `env[DB_PASSWORD] = $DB_PASSWORD`. Replace the ECS tasks after rotation. See [PHP-FPM pool configuration](https://www.php.net/manual/en/install.fpm.configuration.php).
- **Local sidecar for in-memory access.** Run the AWS Workload Credentials Provider (formerly the AWS Secrets Manager Agent) alongside PHP-FPM. Read secrets over localhost HTTP with the provider's token header. Load and validate the required secrets before marking the app ready. Refresh them on a schedule before the provider's cache expires, using `refreshNow=true` from the refresh job. Keep the endpoint private and keep the token and response bodies out of logs. See [AWS Workload Credentials Provider](https://docs.aws.amazon.com/secretsmanager/latest/userguide/workload-credentials-provider.html).
- **APCu for an existing PHP-managed cache.** Use APCu only if you can populate and refresh it through the same PHP-FPM instance outside user requests. A separate PHP CLI process cannot warm the FPM cache. Handle eviction or restart by restoring the cache before serving traffic. See [APCu configuration](https://www.php.net/manual/en/apcu.configuration.php).

**Laravel.** `php artisan config:cache` and `php artisan optimize` write the resolved configuration, including values read from environment variables, to `bootstrap/cache/config.php` in plaintext. See [Laravel configuration caching](https://laravel.com/docs/configuration#configuration-caching).

- **With ECS injection.** Skip both commands when configuration files read secrets from environment variables. Run `php artisan config:clear` if a stale cache exists.
- **With the sidecar or APCu.** Keep secrets out of `config/*.php` and `.env`. Read them in a service provider's `boot` method and apply them with `config()` before any client or connection uses them, for example `config(['database.connections.mysql.password' => $secrets['db_password']])`. The cached file then contains no secret values, so `config:cache` remains safe. Check that `bootstrap/cache/config.php` contains no secret values after deployment.

### 4.2 Rotation

Refresh the cache, restart workers or redeploy so every instance loads the new value. Reinitialize clients or connection pools that retain old credentials.

For supported databases that need high availability, consider the Secrets Manager **alternating users** strategy to keep both sets of credentials valid during rollout. Keep the cache TTL below the overlap window and allow time for refresh retries and connection pool turnover. When the database offers no overlap, coordinate the credential change with a refresh or rollout. Test that new connections succeed after rotation. See [Secrets Manager database rotation strategies](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotation-strategy.html).

### 4.3 Logging and Debug Output

- Log only fields you have chosen to expose, such as an error code or HTTP status. Keep full configuration objects, `process.env`, headers and raw HTTP errors out of logs. An `AxiosError` can carry an `Authorization` header in its request configuration. See [Axios error handling](https://axios-http.com/docs/handling_errors).
- Redact fields such as authorization headers, cookies and tokens before writing logs. Use Pino's `redact` option or a Monolog processor. See [Pino redaction](https://github.com/pinojs/pino/blob/main/docs/redaction.md) and [Monolog processors](https://github.com/Seldaek/monolog/blob/main/doc/01-usage.md#using-processors).
- Set `APP_DEBUG=false` in production to disable Laravel's detailed error responses. Keep `phpinfo()` out of web-accessible code. Use `VITE_*` and `NEXT_PUBLIC_*` only for values safe to expose in a browser bundle. See [Laravel debug mode](https://laravel.com/docs/configuration#debug-mode), [Vite environment variables](https://vite.dev/guide/env-and-mode) and [Next.js environment variables](https://nextjs.org/docs/app/guides/environment-variables).

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

---

## 5. Local Development

- **Local `.env`.** Commit `.env.example` with variable names and blank values, such as `DATABASE_URL=`. If the project uses a local `.env`, copy the template and set development values only. Add `.env` and local secret files to `.gitignore` and `.dockerignore`. Run `git ls-files -- .env` to check whether Git tracks the file. If a `.env` containing real secrets was committed, revoke or rotate them and follow [incident cleanup](#7-secret-scanning--verification). Removing the file from Git's index leaves earlier commits intact.
- **Shared development secrets.** Use AWS IAM Identity Center (SSO) with a role scoped to development, or use the team's Infisical development project. Avoid sending secrets or `.env` files manually. Keep production secrets off developer workstations and out of Infisical development projects.
- **Infisical.** With Laragon's `lglocal`, store multiline PEM keys as Base64. Decode them in memory and treat the encoded values as secrets. For setup and login, see the [Infisical Usage Guide](./InfisicalGuideline.md). For Node.js and PHP commands, see [Run the application](./InfisicalGuideline.md#33-run-the-application).

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

---

## 6. Docker Builds & CI/CD

### 6.1 Private Package Credentials

Pass build credentials with BuildKit `--secret` and consume them in the matching `RUN --mount=type=secret` instruction. Keep credentials out of Dockerfile `ARG` and `ENV` instructions, which can expose values through image metadata or build provenance. Keep secret files outside the build context, and keep secret values out of build logs, layers and exported artifacts. See [Docker build secrets](https://docs.docker.com/build/building/secrets/) and [Docker's `ARG` and `ENV` build check](https://docs.docker.com/reference/build-checks/secrets-used-in-arg-or-env/).

For npm, supply `NPM_TOKEN` to the build command and put the literal `${NPM_TOKEN}` reference in the project's `.npmrc`. For Composer, supply the `COMPOSER_AUTH` JSON to the build command through its environment. Use the matching command and Dockerfile instruction for the project. Copy `.npmrc` only into the dependency installation stage of a multi-stage build and keep it out of the runtime stage, because npm can fail to start when `.npmrc` references an unset variable. See [npm private package authentication](https://docs.npmjs.com/using-private-packages-in-a-ci-cd-workflow/) and [Composer authentication](https://getcomposer.org/doc/articles/authentication-for-private-packages.md).

```bash
docker build --secret id=npm_token,env=NPM_TOKEN .
docker build --secret id=composer_auth,env=COMPOSER_AUTH .
```

```dockerfile
# syntax=docker/dockerfile:1
# Use the matching instruction in the dependency installation stage.
RUN --mount=type=secret,id=npm_token,env=NPM_TOKEN,required=true npm ci
RUN --mount=type=secret,id=composer_auth,env=COMPOSER_AUTH,required=true composer install --no-interaction
```

### 6.2 AWS Deployment Credentials

Use OpenID Connect (OIDC) or a scoped role on a dedicated AWS runner for short-lived AWS credentials. Keep long-lived IAM user keys out of CI secrets. In GitHub Actions, grant `id-token: write` to the deploy job and use `aws-actions/configure-aws-credentials` to assume a deploy role scoped to the target environment. Restrict the role's trust policy to the intended repository and branch or protected GitHub environment. See [GitHub Actions OIDC for AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws).

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

---

## 7. Secret Scanning & Verification

Enable secret scanning with Gitleaks or an equivalent tool.

- **Before commit or push.** Use the Gitleaks hook, or run `gitleaks git --pre-commit --staged --redact=100` from the repository root. GitHub push protection can block pushes that contain detected secrets. See the [Gitleaks pre-commit setup](https://github.com/gitleaks/gitleaks#pre-commit) and [GitHub push protection](https://docs.github.com/en/code-security/concepts/secret-security/push-protection).
- **In CI.** Scan every incoming commit to catch secrets removed by later commits. Fetch the full commit range and block merges on findings. Run `gitleaks git --redact=100` for a Git history scan. Use `--log-opts` to select the range when needed. Redact secrets in scan output and keep unredacted reports out of CI artifacts. See the [Gitleaks documentation](https://github.com/gitleaks/gitleaks#readme).

If a secret is exposed, revoke or rotate it promptly. Remove exposed copies and check where the old value was used.

### Release checklist

- [ ] The workload role can read the secrets for its environment. Confirm that access to secrets in other environments is denied.
- [ ] The application loads required secrets at startup. Test that a missing secret keeps the instance out of service and that the logs contain no secret values.
- [ ] Request handlers make no calls to the remote secret store.
- [ ] Temporary secret files have restricted permissions. The application deletes them when their consumers finish using them.
- [ ] Rotated secrets reach all running consumers through the configured refresh, restart or deployment process.
- [ ] The deploy job uses temporary AWS credentials. Private package credentials reach only the build step that needs them.
- [ ] Secret scanning passes. Images, build artifacts and logs contain no secret values.

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

---

## 8. References

- [BWV Infisical Usage Guide](./InfisicalGuideline.md)
- [BWV Web Security Rules](../WebSecurityRules.md)
- [AWS Secrets Manager best practices](https://docs.aws.amazon.com/secretsmanager/latest/userguide/best-practices.html)
- [AWS Systems Manager Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)
- [Gitleaks documentation](https://github.com/gitleaks/gitleaks#readme)

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>
