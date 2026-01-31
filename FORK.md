# OpenWand Fork

OpenWand is a consumer-friendly fork of [OpenWork](https://github.com/different-ai/openwork) by Different AI.

## Why This Fork Exists

OpenWork is powerful but designed for technical users. It exposes concepts like:
- MCPs (Model Context Protocol)
- Plugins and NPX commands
- Skills as `.md` files
- JSON configuration
- Terminal-style interfaces

**OpenWand's mission**: Make AI workflows accessible to *everyone* - including your 70-year-old grandparent.

## Guiding Principles

### 1. No Tech Jargon
| OpenWork Term | OpenWand Term |
|---------------|---------------|
| MCP Server | App Connection |
| Plugin | Add-on |
| Skill | Recipe |
| Command | Quick Action |
| Workspace | Project |
| Session | Conversation |
| Permission | "Allow access?" |

### 2. No Code Visibility
- No `.md` files shown in UI
- No JSON configuration screens
- No NPX/terminal commands
- No "developer mode" by default

### 3. Grandparent-Friendly UX
- Large touch targets
- Clear, simple language
- Guided wizards instead of forms
- Friendly illustrations and icons
- "Are you sure?" confirmations for important actions

### 4. Progressive Disclosure
- Start simple, reveal complexity only if needed
- Advanced features hidden behind "Show more options"
- Power users can unlock full OpenWork features

## Relationship with Upstream

This fork maintains compatibility with OpenWork's core:
- Same OpenCode engine underneath
- Same file formats (just hidden from users)
- Can sync security fixes from upstream

We diverge on:
- UI/UX philosophy
- Default visibility of technical features
- Branding and terminology

## Attribution

OpenWand is built on the excellent work of the [Different AI](https://github.com/different-ai) team and the OpenWork/OpenCode community. Thank you for making this possible with open source.
