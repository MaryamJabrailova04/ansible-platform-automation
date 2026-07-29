# Ansible Linux Baseline

A production-style Ansible project for applying a consistent Linux
baseline across Debian-based and Red Hat-based systems.

## Project Objective

The project automatically discovers the target operating system and
applies the appropriate package, user, common configuration, and SSH
security policies without requiring hosts to be manually separated by
Linux distribution.

## Supported Platforms

- Ubuntu
- Debian
- Rocky Linux
- Red Hat Enterprise Linux

## Key Features

- Automatic operating system discovery
- Distribution-aware package management
- Common directory and MOTD configuration
- Dedicated Ansible automation account
- SSH public-key authentication
- Passwordless sudo configuration
- SSH hardening using drop-in configuration
- Direct root SSH login disabled
- Password-based SSH authentication disabled
- SSH configuration syntax validation
- Security login banner
- Idempotent playbook execution

## Architecture

```text
Ansible Control Node
        |
        | SSH public-key authentication
        v
Managed Linux Servers
        |
        +-- OS Discovery
        +-- Package Management
        +-- Common Baseline
        +-- User Management
        +-- Security Baseline
