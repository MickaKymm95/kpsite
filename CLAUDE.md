# CLAUDE.md - AI Assistant Guidelines for kpsite

## Project Overview

**kpsite** is a photographer's portfolio website ("Site photographe" in French). This is an early-stage project being developed to showcase photography work.

**Repository:** MickaKymm95/kpsite
**Status:** Initial development phase
**Primary Language:** French (content), English (code/documentation)

## Project Structure

```
kpsite/
├── README.md          # Project overview
├── CLAUDE.md          # AI assistant guidelines (this file)
└── [future directories will be documented as created]
```

### Planned Directory Structure

As the project develops, expect the following structure:

```
kpsite/
├── src/               # Source code
│   ├── components/    # Reusable UI components
│   ├── pages/         # Page templates/routes
│   ├── styles/        # CSS/SCSS stylesheets
│   └── assets/        # Images, fonts, icons
├── public/            # Static public assets
├── tests/             # Test files
├── docs/              # Additional documentation
└── config/            # Configuration files
```

## Development Guidelines

### Git Workflow

1. **Branch naming:** Use descriptive branch names prefixed with the type:
   - `feature/` - New features
   - `fix/` - Bug fixes
   - `docs/` - Documentation updates
   - `refactor/` - Code refactoring
   - `claude/` - AI-assisted development branches

2. **Commits:**
   - Write clear, descriptive commit messages
   - Use present tense ("Add feature" not "Added feature")
   - Keep commits focused and atomic
   - SSH commit signing is enabled

3. **Push commands:** Always use `git push -u origin <branch-name>`

### Code Style Conventions

When code is added to this project, follow these conventions:

1. **HTML/CSS:**
   - Use semantic HTML5 elements
   - Follow BEM naming convention for CSS classes
   - Mobile-first responsive design
   - Optimize images for web (WebP format preferred)

2. **JavaScript (if used):**
   - Use modern ES6+ syntax
   - Prefer `const` and `let` over `var`
   - Use meaningful variable and function names
   - Add JSDoc comments for functions

3. **General:**
   - Use 2 spaces for indentation
   - UTF-8 encoding for all files
   - LF line endings
   - No trailing whitespace

### Photography Website Considerations

This is a photography portfolio site, so keep in mind:

1. **Performance:**
   - Implement lazy loading for images
   - Use responsive images (srcset)
   - Optimize all images before adding to repo
   - Consider CDN for image delivery

2. **Visual Design:**
   - Clean, minimal design to highlight photos
   - High contrast for image visibility
   - Consider dark mode support
   - Fast load times are critical

3. **Accessibility:**
   - Alt text for all images
   - Keyboard navigation support
   - ARIA labels where appropriate
   - Color contrast compliance (WCAG 2.1)

## Commands

No build system is currently configured. This section will be updated as the project develops.

### Future Expected Commands

```bash
# Development server (once configured)
npm run dev

# Build for production
npm run build

# Run tests
npm test

# Lint code
npm run lint
```

## Testing

No testing framework is currently configured. When tests are added:

1. Place test files in `tests/` directory
2. Name test files with `.test.js` or `.spec.js` suffix
3. Write tests for all new features
4. Maintain good test coverage

## AI Assistant Instructions

When working on this codebase:

1. **Before making changes:**
   - Read relevant files to understand context
   - Check existing patterns and conventions
   - Consider the photography portfolio use case

2. **When implementing features:**
   - Keep solutions simple and focused
   - Prioritize user experience and performance
   - Consider mobile users (responsive design)
   - Don't over-engineer

3. **When adding images or assets:**
   - Never commit large unoptimized images
   - Use appropriate formats (WebP, SVG for icons)
   - Include proper alt text

4. **For French content:**
   - Preserve French text in UI/content
   - Use proper French typography (guillemets « », etc.)
   - Handle special characters properly (accents)

5. **Commit practices:**
   - Make atomic commits
   - Write clear commit messages
   - Don't commit sensitive data (API keys, credentials)

## Dependencies

No dependencies are currently configured. This section will be updated when package management is set up.

## Configuration Files to Expect

As the project develops, these configuration files may be added:

- `package.json` - Node.js dependencies and scripts
- `.gitignore` - Files to exclude from version control
- `.editorconfig` - Editor settings consistency
- `.prettierrc` - Code formatting rules
- `.eslintrc` - JavaScript linting rules
- `tsconfig.json` - TypeScript configuration (if used)

## Deployment

Deployment strategy not yet defined. Common options for photography portfolios:

- Static hosting (Netlify, Vercel, GitHub Pages)
- Traditional hosting with custom domain
- Headless CMS with static generation

## Contact

Repository owner: MickaKymm95

---

*This document should be updated as the project evolves and new conventions are established.*
