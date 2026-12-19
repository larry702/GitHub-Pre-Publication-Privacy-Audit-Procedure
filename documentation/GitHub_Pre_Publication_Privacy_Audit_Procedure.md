# GitHub Pre-Publication Privacy Audit Procedure

**Revision:** P05  
**Revision date:** 19 December 2026  
**Status:** Publication candidate — pending final privacy audit  
**Case study:** [GitHub Backup with Gickup](https://github.com/larry702/GitHub-Backup-with-Gickup), 18 December 2026

## 1.0 The objective

Before making my Gickup repository public, I wanted reasonable confidence that its files and Git history did not disclose information I intended to keep private. The aim was not guaranteed anonymity or a forensic investigation.

Books and theory provide a foundation, but practical experience, persistence and experimentation develop engineering judgement. This account follows a real investigation, including an unsuccessful approach and an unexpected result. Consider what you would do at each decision point before reading the decision made in the project.

The commands and outputs below are drawn from the original investigation. For publication privacy, sample directory paths and an account identifier have been substituted for their original values. The original Docker commands were successfully executed, but the commands containing these substitutions have not been tested. Readers must replace the sample paths with values appropriate to their own environment before executing the commands. The account identifier is a substitution in the displayed output, not a command parameter. Other proposed improvements are explicitly identified as untested. Do not copy commands blindly into a production environment.

## 2.0 Decide what needs protecting

| Information | Policy in this project |
|---|---|
| Public pseudonym, GitHub noreply addresses | Permitted |
| Equipment models and sanitised configurations | Permitted |
| Personal names, contact details and location | Private |
| Actual internal addresses, credentials and identifying metadata | Private |

Git history matters because deleting a sensitive value from the current version of a file does not necessarily remove it from earlier commits. Documents and screenshots also require separate review because text searches do not reliably examine binary content.

One of the objectives was to avoid spending money on subscription services or specialist software to perform the privacy audit.

Modern computers often contain software and tools whose capabilities extend well beyond the tasks for which they were originally acquired. Before purchasing additional software or services, it is worth asking a simple question:

**What can I achieve with the resources I already have?**

This investigation adopted that approach by reusing existing software and infrastructure, performing proportionate checks and avoiding the creation of unnecessary access credentials.

Our reuse of the Gickup container to perform a privacy audit is a practical demonstration of that principle. Gickup was acquired to back up repositories, but subsequently used its existing Git capabilities for an entirely different purpose.

## 3.0 First attempt (it failed) — Windows PowerShell

**Objective:** Obtain a local repository mirror for inspection. The command requires Git to be available in the PowerShell session and authorised access to the repository. The original attempt used a standard non-administrator session.

The first attempt was a temporary mirror clone, BEFORE the manual Gickup refresh. It was not a successful examination of the backup.

```powershell
$auditPath = Join-Path $env:TEMP (
  'Gickup_Privacy_Audit_' + (Get-Date -Format 'yyyyMMdd_HHmmss')
)

git clone --mirror `
  https://github.com/larry702/GitHub-Backup-with-Gickup.git `
  $auditPath

if ($LASTEXITCODE -eq 0) {
  Write-Host "PASS: Repository cloned successfully" -ForegroundColor Green
} else {
  Write-Warning "Repository clone failed"
}
```

### Actual results — original PowerShell transcript

18 December 2026, 11:10:00; Windows PowerShell 5.1.26100.9818; standard non-administrator session. Sanitised extract: repeated errors and workstation identifiers omitted; line wrapping normalised.

```text
SESSION-CLASS:USER
git : The term 'git' is not recognized as the name of a cmdlet, function, script file, or operable program. Check the spelling of the name, or if a path was included, verify that the path is correct and try again.
At line:1 char:1
+ git clone --mirror `
+ ~~~
    + CategoryInfo          : ObjectNotFound: (git:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException
WARNING: Repository clone failed
```

### Interpretation and decision

Git was unavailable to this PowerShell session. No GitHub connection or authentication was attempted by the clone. No mirror was created by it. Whether Git was absent or merely unavailable through PATH was not established and did not need investigation. 

The objective was obtaining a usable repository mirror, not installing Git on Windows. Instead of investigating installation, PATH or authentication, reuse the existing Gickup mirror and Git inside its Docker image. Refresh the backup first. Do not repeat the failed Windows clone when a suitable mirror exists.


**Lesson:** A technical failure does not automatically create a requirement to fix it. A future Windows implementation should check Git availability first; `$LASTEXITCODE` alone can retain an earlier native command's exit status after a command-not-found error. This improvement was not implemented or tested.

**Try it yourself (suggested, not executed here):** In a standard PowerShell session, use `Get-Command git -ErrorAction SilentlyContinue` to check availability. Interpret the result before attempting a clone. If available, use your own disposable repository and temporary directory, not the original project's repository. No installation is required for the prerequisite check.

## 4.0 Reuse an existing repository mirror (success)

Instead of installing or troubleshooting Git on Windows, I refreshed the existing Gickup backup using Synology DSM Task Scheduler. The existing Uptime Kuma monitor showed green, as reported at the time. This was evidence of the reported backup status, not proof that the intended commit was present. The commit was subsequently checked in the audit.

If you already have an appropriate local mirror, consider reusing it. If not, an authorised clone may be a suitable alternative. Confirm the mirror is current before relying on it.

For details of how the local mirror was established and maintained, refer to the [Gickup Installation User Guide](https://github.com/larry702/GitHub-Backup-with-Gickup/blob/main/documentation/Gickup_Installation_User_Guide_P01.pdf), particularly Chapter 08 — DSM Task Scheduler, which describes scheduled repository retrieval and local backup tasks. Gickup is not a prerequisite for this audit; an equivalent local Git repository containing the intended history can be used.

### 4.1 Consolidated repository audit

PuTTY is the Windows terminal application; SSH (Secure Shell) is the connection protocol. The original session started on 18 December 2026 at 11:13:20. Connect to the DS1522+ using authorised credentials and Docker administrative access. Prerequisites: refreshed mirror, existing Gickup image, Docker, and correct repository path. The original session used the following commands, with the directory path substituted for publication:

**Note:** `/example/docker` represents the absolute directory path to your Docker environment. Replace it with the actual directory path on your equipment.

```bash
sudo -i
cd /example/docker
```

The `cd` command changes the current working directory. The leading `/` indicates that the path starts from the root of the filesystem. The `sudo -i` command starts a privileged login shell.

A mistyped directory command preceded the successful `cd`; it did not affect the audit. A persistent root shell is not necessarily required; use only authorised privileges. Docker administrative access is powerful even with a read-only mount. Existing image supplies Git; container network disabled and repository mounted read-only. The image tag was already present; network isolation of the container does not prevent Docker itself pulling a missing image. Original executed command (directory path substituted; terminal prompts and wrapping removed):

**Note:** `/example/gickup` represents the directory path to your Gickup installation. Replace it with the actual path on your equipment. If auditing a different repository, also replace the GitHub username and repository name accordingly. The `/repo:ro` portion mounts the repository at `/repo` inside the container with read-only access. The image tag identifies the image used in the original investigation; use an appropriate locally available image containing Git and the required shell tools.

```bash
sudo docker run --rm \
  --network none \
  --entrypoint /bin/sh \
  -v /example/gickup/repositories/github.com/larry702/GitHub-Backup-with-Gickup.git:/repo:ro \
  buddyspencer/gickup:sha-df88153 \
  -c '
    cd /repo || exit 1
    export GIT_CONFIG_COUNT=1
    export GIT_CONFIG_KEY_0=safe.directory
    export GIT_CONFIG_VALUE_0=/repo

    echo "=== REPOSITORY INTEGRITY ==="
    git fsck --full || exit 1

    echo "=== LATEST COMMIT ==="
    git log -1 --format="%h | %cs | %s"

    echo "=== COMMIT COUNT ==="
    git rev-list --all --count

    echo "=== CURRENT FILES ==="
    git ls-tree -r --name-only HEAD

    echo "=== AUTHOR PRIVACY ==="
    git log --all --format="%ae%n%ce" |
      sort -u |
      awk "
        /@users\.noreply\.github\.com$/ {safe++; next}
        {other++}
        END {
          print \"GitHub noreply addresses:\", safe+0
          print \"Other addresses:\", other+0
        }
      "

    echo "=== HISTORICAL PRIVACY SCAN ==="

    scan() {
      printf "\n--- %s ---\n" "$1"
      git rev-list --all |
        while read -r commit; do
          git grep -I -l -i -E "$2" "$commit" --
          result=$?
          if [ "$result" -gt 1 ]; then
            echo "SCAN ERROR: $commit"
          fi
        done |
        sed -E "s/^[0-9a-f]{40}://" |
        sort -u
    }

    scan "Possible GitHub credentials" \
      "gh[pousr]_[A-Za-z0-9]{30,}|github_pat_[A-Za-z0-9_]{30,}"

    scan "Possible private keys" \
      "BEGIN ([A-Z]+ )*PRIVATE KEY"

    scan "Possible internal IP addresses" \
      "(192\.168|10\.[0-9]{1,3}|172\.(1[6-9]|2[0-9]|3[01]))\.[0-9]{1,3}\.[0-9]{1,3}"

    scan "Possible heartbeat URLs" \
      "/api/push/[A-Za-z0-9_-]{8,}"

    scan "Possible email addresses" \
      "[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}"

    echo
    echo "=== SCAN COMPLETE ==="
  '
```

#### Actual results

```text
=== REPOSITORY INTEGRITY ===
=== LATEST COMMIT ===
6af5696 | 2026-12-18 | Update documentation directory README to R02
=== COMMIT COUNT ===
25
=== CURRENT FILES ===
README.md
configuration/conf.yml
configuration/docker-compose-gickup.yml
documentation/Gickup_Installation_User_Guide_P01.pdf
documentation/GitHub_Repository_Backup_Recovery_Gickup.md
documentation/README.md
images/README.md
images/uptime_kuma_status_page.png
scripts/gickup_backup.sh
scripts/gickup_repository_backup.sh
scripts/gickup_restore.sh
=== AUTHOR PRIVACY ===
GitHub noreply addresses: 1
Other addresses: 1
=== HISTORICAL PRIVACY SCAN ===

--- Possible GitHub credentials ---

--- Possible private keys ---

--- Possible internal IP addresses ---

--- Possible heartbeat URLs ---

--- Possible email addresses ---

=== SCAN COMPLETE ===
```

No pattern matches or scan errors reported. Git fsck completed sufficiently for subsequent steps to run. Email classification required REVIEW, not a confirmed privacy failure. The count is unique author/committer email addresses, not commits. The 11-file inventory describes HEAD only; the pattern scan traverses reachable commits and skips binary files. The completion banner is not proof of every scan succeeding.

**Decision:** Investigate only the unclassified email address. Do not repeat the full audit or rewrite history without identifying a material concern.


**Lesson:** Consolidate repetitive checks and investigate the actual outstanding finding. Adapt the repository mount path and locally available image for another environment. Do not run the original command on a production host without permission. A student can use a disposable Git repository to explore commit history and pattern matching instead.

### 4.2 Investigate the unexpected email result

Before reading the follow-up, consider whether one unclassified address proves a privacy breach. Would you repeat the entire audit, rewrite history, or examine the specific finding first?

Original executed command (directory path substituted):

Use the same repository path and image substitutions described in Section 4.1.

```bash
sudo docker run --rm \
  --network none \
  --entrypoint /bin/sh \
  -v /example/gickup/repositories/github.com/larry702/GitHub-Backup-with-Gickup.git:/repo:ro \
  buddyspencer/gickup:sha-df88153 \
  -c '
    git -c safe.directory=/repo -C /repo \
      log --all --format="%ae%n%ce" |
      sort -u
  '
```

User returned (account identifier substituted):

```text
[account-id]+larry702@users.noreply.github.com
noreply@github.com
```

Both email addresses were permitted under the publication privacy requirements established in [Section 2.0 — Decide what needs protecting](#20-decide-what-needs-protecting). This was a targeted follow-up command, not a modified and rerun consolidated audit. The original classifier only recognised the users.noreply.github.com domain and therefore counted GitHub's system address as Other. No personal email found in these fields. For future use recognise the exact system address too. Do not print unknown addresses into a shareable report; inspect locally.

#### Decision and lesson

No personal email was identified in the examined author/committer email fields. No history rewrite or further email investigation was required. Recognising the exact system address in a future classifier is a proposed improvement, not a tested change. An unexpected test result is not automatically evidence of a defect; a test may have an incomplete definition of acceptable results.

## 5.0 Decide whether publication is justified

The historical text scan reported no pattern matches or scan errors across the reachable history, and the targeted follow-up classified both email addresses as acceptable. A separate PDF and screenshot review was reported as satisfactory, but reproducible output for that review was not retained. Not every PDF illustration was inspected and local binary files were not compared with the GitHub copies.

The MIT licence and an updated engineering record were committed after the 25-commit scan. The repository was subsequently made public, as confirmed by the author. A repeat scan of the final publication revision is not established by the retained evidence. This is an important limitation, not evidence that the later commits contained private information.

### Checklist for future publication

- Confirm the mirror represents the intended publication revision.
- Check repository integrity, current files, reachable history and author/committer identity fields.
- Review findings locally; do not share raw secrets or identifying output.
- Review documents, screenshots and relevant GitHub-hosted material separately.
- Review any changes made after the audit before publication.
- Resolve material findings, record incomplete checks and explicitly accept remaining limitations before changing visibility.

### What the original audit could not establish

The scan skipped binary files and did not cover every credential format, personal name, public IP address or location. Locally reachable refs may not represent all GitHub-hosted material, such as issues, discussions, wikis and release assets. The original shell pipelines did not reliably propagate every possible failure; the completion banner is not proof of full coverage. The original classifier also did not recognise the exact GitHub system email address.

For future reuse, improve error handling, count successfully checked commits, check author and committer names locally, and recognise explicitly approved email addresses. These are proposed improvements, not tested features of the original command.

## 6.0 Lessons to take into your own projects

| Experience | Engineering lesson |
|---|---|
| Git was unavailable in PowerShell | A technical failure does not automatically need fixing if another suitable route meets the objective. |
| Existing Gickup mirror and Docker image were reused | Check what you already have before introducing new tools. |
| Multiple checks were consolidated | Reduce repetitive effort while retaining meaningful evidence. |
| One email address was unclassified | Investigate an unexpected result before assuming a defect. |
| The investigation had limitations | Distinguish what was verified from what was assumed. |

Try the prerequisite check in Section 3.0 on your own computer. If Git is available, a disposable local repository with invented, non-sensitive test data can be used to explore history and email metadata. This is a suggested exercise, not an additional test performed during the original investigation. Different environments may require different commands and permissions.

Persistence does not mean pursuing every possible technical problem. It means continuing towards the original objective, experimenting where useful, and recognising when the available evidence is sufficient to make a proportionate decision.

## 7.0 Applying the procedure to your own repository

The original investigation used Synology and Gickup because they were already available. The following reusable workflow does not require either. It is a proposed adaptation of the original investigation, not a separately executed audit.

1. **Define your privacy requirements.**

   Decide which identities, addresses, credentials and other information may be published and which must remain private.

   As a recommended minimum, treat the following information as private:

   - Actual internal and public IP addresses associated with your infrastructure.
   - Private email addresses.
   - API keys, access tokens and other authentication credentials.
   - Passwords and recovery codes.
   - Personal contact details and physical addresses.

   This is a recommended starting point, not an exhaustive list. Adapt your privacy requirements to your own circumstances before beginning the audit.

   Refer to [Section 2.0 — Decide what needs protecting](#20-decide-what-needs-protecting) for an example.

2. **Obtain a current local copy.**

   - Reuse a suitable mirror or create an authorised mirror clone using Git.
   - In a terminal with Git installed, run `git clone --mirror <repository-url> audit.git` (replace the placeholder with your repository URL).
   - Keep the copy private and use existing authorised authentication; never embed credentials in the URL.
   - Enter the mirror directory before running Git commands.

3. **Verify the copy.**

   - `git fsck --full` — check repository integrity.
   - `git log -1 --format="%h | %cs | %s"` — identify the latest HEAD commit.
   - `git rev-list --all --count` — count reachable commits.
   - `git ls-tree -r --name-only HEAD` — list current files.

   Compare the commit and relevant refs with the intended publication state. Stop and investigate integrity errors or missing history.

4. **Review identity and historical content.**

   - Inspect author and committer names and emails locally using `git log --all --format="%an <%ae> | %cn <%ce>"`.
   - Adapt the historical pattern checks in Section 4.1 to your environment and privacy policy.
   - Investigate errors and review matches privately.

   The Docker wrapper is specific to the original environment; the Git checks themselves can run wherever suitable Git and shell tools are available. Do not treat an empty result as proof of complete coverage.

5. **Review material outside the text scan.**

   Inspect the following separately, including metadata where appropriate:

   - Documents, screenshots and other binary files.
   - Relevant GitHub-hosted content.

6. **Resolve findings and verify the final revision.**

   - Investigate unexpected results before deciding on corrective action.
   - If a real credential is exposed, revoke or rotate it; removing it from a file alone is insufficient.
   - Recheck affected material and any changes made since the audit.

7. **Make and record the publication decision.**

   Record:

   - The revision examined.
   - Checks performed.
   - Outstanding limitations.
   - The acceptance decision.

   Keep raw sensitive evidence private. Do not publish while material privacy concerns remain unresolved.

For a first experiment, use a disposable repository containing invented test data rather than real credentials or personal information. Add a harmless marker, commit it, remove it in a later commit, and examine whether a history search still finds it. This illustrates why reviewing only the current files is insufficient. This exercise is suggested, not a test performed during the original investigation.

The stopping criterion is reasonable confidence against the defined privacy requirements, with material findings resolved and remaining limitations understood — not guaranteed anonymity.

## Revision history

| Revision | Date | Description |
|---|---|---|
| P01 | 19 December 2026 | First public-facing draft derived from the private R03 engineering record. No new audit execution. |
| P02 | 19 December 2026 | Standardised section numbering, cross-referenced the Gickup installation guide and added a reusable audit workflow. No new audit execution. |
| P03 | 19 December 2026 | Added privacy recommendations and internal policy cross-references; improved Section 7.0 readability. No new audit execution. |
| P04 | 19 December 2026 | Clarified command placeholders and substituted output, expanded the rationale for reusing existing resources, and revised the outcome-based section headings. No new audit execution. |
| P05 | 19 December 2026 | Publication candidate; preserved author editorial changes from P04a and recorded successful documentation link verification as confirmed by the author. Final privacy audit pending. No new audit execution. |
