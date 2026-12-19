# GitHub Pre-Publication Privacy Audit Procedure

**A practical approach to reviewing GitHub repositories before public release, developed through a real engineering investigation.**

## Overview

Before changing a GitHub repository from Private to Public, how can you establish reasonable confidence that it does not contain information you would prefer to keep private?

This project originated from a real engineering investigation undertaken before publishing [GitHub Backup with Gickup](https://github.com/larry702/GitHub-Backup-with-Gickup).

The investigation was documented to preserve the practical experience, original commands, actual results, unsuccessful approaches, engineering decisions and lessons learned.

## Project Objectives

- Provide a practical, reusable and proportionate privacy audit procedure.
- Identify potentially sensitive information before publication.
- Examine current repository files and Git commit history.
- Make effective use of existing software and infrastructure.
- Develop engineering judgement through practical experience.

The objective is reasonable publication privacy, not guaranteed anonymity.

## Technical Documentation

[**GitHub Pre-Publication Privacy Audit Procedure**](documentation/GitHub_Pre_Publication_Privacy_Audit_Procedure.md)

The document follows the original investigation from its unsuccessful first attempt through to the publication decision.

It covers:

- Defining publication privacy requirements.
- An unsuccessful Windows PowerShell approach.
- Successful reuse of an existing repository mirror.
- Consolidated repository integrity and privacy checks.
- Investigation of unexpected results.
- Publication acceptance criteria and known limitations.
- Applying the procedure to your own repository.

Synology and Gickup are not prerequisites for applying the general procedure.

## Learning Through Practical Experience

Books and theory provide an important foundation, but they are no substitute for practical experience, persistence and experimentation.

Rather than presenting only the finished technical solution, this project explores how the investigation progressed, what problems were encountered and why particular engineering decisions were made.

Readers are encouraged to question assumptions, examine their own results and develop their own engineering judgement.

## Engineering Philosophy

**What can I achieve with the resources I already have?**

Before purchasing additional software or services, consider whether existing resources can achieve the objective.

Keep solutions proportionate to the problem, avoid unnecessary complexity, control scope creep and recognise when the original objective has been achieved.

## Repository Structure

| Location | Purpose |
|---|---|
| README.md | Project introduction and navigation |
| documentation/ | Technical privacy audit procedure and practical engineering lessons |

## Related Project

[GitHub Backup with Gickup](https://github.com/larry702/GitHub-Backup-with-Gickup) — the original project from which this privacy audit procedure was developed.
