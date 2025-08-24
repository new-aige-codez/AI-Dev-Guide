# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an AI Consulting Framework web application that guides users through structured AI-powered software development workflows. The project consists of static HTML pages organized into three paths (A, B, C) with varying levels of planning depth and complexity.

## Architecture

### Three Development Paths:
- **Path A (Yellow)**: Fast MVP development (4 steps)
- **Path B (Blue)**: Balanced approach (6 steps)  
- **Path C (Green)**: Comprehensive planning (8 steps)

### File Structure:
- `index.html` - Main landing page with path selection
- `step[1-8]-[a|b|c].html` - Individual step pages for each path
- `css/` - Shared styling with path-specific progress CSS
  - `framework-base.css` - Common styles for all pages
  - `path-[a|b|c]-progress.css` - Path-specific progress bars and tick marks

### Key Design Patterns:
- Each step page contains:
  - System prompt section (for AI interactions)
  - Chat instructions with tabbed interface
  - Progress bar with tick marks
  - Navigation to previous/next steps
  - Phase gate reminders between major steps

## Development Commands

This is a static HTML project with no build process. To develop:

```bash
# Open the project in VS Code with workspace settings
code Consulting_Dev.code-workspace

# Test locally - open any HTML file directly in browser
# No local server required for basic testing

# For live reload during development (if needed)
# Install Live Server VS Code extension or use:
python -m http.server 8000
# or
npx serve .
```

## Working with the Codebase

### Making Changes to Step Pages:
1. Each path has its own color theme maintained through CSS classes
2. Progress bars update automatically based on step number
3. Chat instructions should maintain consistent tabbing structure

### Progress Bar Configuration:
- Path A: 4 steps (25%, 50%, 75%, 100%)
- Path B: 6 steps (16.66%, 33.33%, 50%, 66.66%, 83.33%, 100%)
- Path C: 8 steps (12.5%, 25%, 37.5%, 50%, 62.5%, 75%, 87.5%, 100%)

### Navigation Structure:
- All pages link back to `index.html` via home icon
- Each step links to next/previous steps in same path
- Navigation buttons use path-specific colors

## Version Control

The project uses Git with these key branches/tags:
- `main` - Production branch
- `v1.0-path-a-complete` - Baseline with Path A fully implemented
- Work-in-progress tracked in `IMPLEMENTATION_LOG.md` and `PROGRESS_CHECKPOINT.md`

## MCP Tools Integration

This project leverages MCP (Model Context Protocol) tools for enhanced functionality:

### Exa.ai Tools
- **web_search_exa**: Quick searches for trends, patterns, best practices, and current information
  - Market analysis and competitor research (Step 2)
  - UI/UX patterns and design systems (Step 3)
  - Technology comparisons and benchmarks (Step 4)
  - Security updates and vulnerabilities (Step 5)
  - Project estimation data (Step 6)
  
- **crawling**: Deep website analysis and content extraction
  - Competitor feature analysis (Step 2)
  - Framework documentation review (Step 4)
  - Security compliance documentation (Step 5)
  
- **deep_researcher_start**: Complex multi-source research
  - Enterprise architecture patterns (Step 4)
  - Security compliance frameworks (Step 5)
  - Production troubleshooting (Steps 7-8)

### Other MCP Tools
- **Serena**: Code analysis and dependency checking
- **Linear**: Project management and ticket tracking
- **REF**: Documentation and reference lookup
- **Playwright**: Browser automation and UI testing

## Testing Checklist

When making changes, verify:
- [ ] Navigation links work correctly
- [ ] Progress bars show correct percentages
- [ ] Tick marks align with step positions
- [ ] Color themes are consistent within paths
- [ ] Chat instruction tabs function properly
- [ ] Phase gate reminders appear at correct transitions