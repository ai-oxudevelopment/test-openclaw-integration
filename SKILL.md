---
name: discussion-club
description: Discussion Club skill for OpenClaw. Use for managing discussions, forums, or community engagement within projects.
---

# Discussion Club Skill

## Overview

This skill provides discussion and community management capabilities for OpenClaw. It enables:
- Creating and managing discussion threads
- Forum-style community engagement
- Integration with project management tools
- Threaded conversations and comments

## Usage

When a user asks to create or manage discussions, use this skill for:
- Starting discussion threads on topics
- Managing conversation flow
- Archiving discussions
- Integrating with project tools

## Quick Commands

### Create Discussion Thread

```bash
# Create a new discussion thread
discussion-club create --topic "New Feature Request" --description "Describe your feature idea"
```

### List Discussions

```bash
# List all active discussions
discussion-club list --limit 20
```

### Add Comment

```bash
# Add a comment to existing discussion
discussion-club comment 123 --body "Additional information"
```

### Archive Discussion

```bash
# Archive a completed discussion thread
discussion-club archive 456
```

### Search Discussions

```bash
# Search for discussions by keyword
discussion-club search --query "feature request" --limit 10
```

## Common Patterns

### Full Discussion Workflow
```bash
# Create discussion with initial post
THREAD_ID=$(discussion-club create --topic "Product Feedback" --body "Share your thoughts")

# Add follow-up comments
discussion-club comment $THREAD_ID --body "I've also noticed..."

# Monitor discussion
discussion-club view $THREAD_ID --comments
```

### Moderation Workflow
```bash
# Flag inappropriate content
discussion-club flag 789 --reason "inappropriate"

# Close discussion
discussion-club close 456 --reason "resolved"
```

### Integration with Projects

```bash
# Link discussion to project milestone
discussion-club link-to-milestone 456 --milestone "v1.0 release"

# Archive discussions after milestone
discussion-club archive-by-milestone "v1.0 release"
```

## Important Notes

### Thread Management
- **Create thread**: Start new discussion on specific topic
- **Comment thread**: Add follow-up comments
- **Archive thread**: Mark thread as read-only

### Discussion Types
- **Product Feedback**: Collect user input on features
- **Bug Reports**: Track and prioritize issues
- **Q&A**: Answer questions from community
- **Announcements**: Official updates and news

### Moderation
- **Flag**: Mark content for review
- **Close**: Resolve and archive discussions
- **Delete**: Permanently remove discussions (admin only)

### Search
- **Full-text search**: Find discussions by keywords
- **Tag-based search**: Filter by tags or categories
- **Date-based search**: Filter by creation date

### Integration
- **Projects**: Link discussions to milestones
- **Issues**: Convert discussions to trackable items
- **Wiki**: Create knowledge base from discussions

## Troubleshooting

### Common Errors

**Error: "Discussion not found"**
- Verify discussion ID is correct
- Check discussion visibility settings

**Error: "Permission denied"**
- Ensure user has permission to create discussions
- Check organization settings

**Error: "Search failed"**
- Check search query syntax
- Verify index is up to date

### Rate Limits

Discussion API may have rate limits. When you see errors like:
- "API rate limit exceeded"
- "Too many requests"

Wait for rate limit to reset (typically 1 hour) before continuing.
