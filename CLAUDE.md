# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a browser extension built with [Plasmo Framework](https://docs.plasmo.com/), a React-based framework for building browser extensions. The extension includes both a popup interface and content script functionality.

## Development Commands

```bash
# Start development server with hot-reload
pnpm dev

# Create production build
pnpm build

# Package extension for distribution
pnpm package
```

After running `pnpm dev`, load the extension from the `build/chrome-mv3-dev` directory in your browser's extension management page.

## Architecture

### File Structure

- **`src/popup.tsx`**: Extension popup UI (activated when clicking the extension icon)
- **`src/content.tsx`**: Content script that injects UI into web pages
- **`src/features/`**: Shared React components used across popup and content scripts
- **`src/style.css`**: Tailwind CSS with custom Shadow DOM configuration
- **`assets/`**: Static assets like icons

### Key Technical Details

**Tailwind CSS Prefix**: All Tailwind classes use the `plasmo-` prefix to avoid conflicts with host page styles (configured in `tailwind.config.js`). Always use `plasmo-` prefixed classes (e.g., `plasmo-flex`, `plasmo-px-4`).

**Shadow DOM in Content Scripts**: The content script uses Plasmo's Shadow DOM for style isolation. The `getStyle()` function in `src/content.tsx` handles critical CSS transformations:

- Converts `:root` selectors to `:host(plasmo-csui)` for Shadow DOM scoping
- Transforms `rem` units to `px` to ensure consistent sizing independent of host page styles

**Import Path Alias**: Use `~` to reference files from the `src/` directory (e.g., `~features/count-button`).

### Adding New Extension Pages

- **Options page**: Create `src/options.tsx` with a default exported React component
- **New popup**: Modify `src/popup.tsx`
- **Content script**: Modify `src/content.tsx` (or create additional content scripts)
- **Background script**: Create `src/background.ts`

### Manifest Configuration

Host permissions and other manifest settings are configured in `package.json` under the `manifest` key. Currently allows HTTPS access to all URLs.

## Development Notes

- The extension auto-reloads during development when source files change
- Plasmo automatically generates the manifest file based on your project structure
- For production deployment, first upload a manual build to establish store credentials, then use the [bpp GitHub action](https://docs.plasmo.com/framework/workflows/submit) for automated submissions
