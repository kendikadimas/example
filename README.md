# Scalable UI Component Library

![Storybook Preview](./public/screenshots/storybook-preview.png)

A professional, fully-typed, and accessible UI component library built with React, TypeScript, Tailwind CSS, and documented with Storybook.

## Features

- ⚡️ **React & TypeScript**: Modern development with full type safety.
- 🎨 **Tailwind CSS**: Utility-first styling with a scalable design system.
- ♿ **Accessible**: Built with Radix UI primitives to ensure WAI-ARIA compliance.
- 📚 **Storybook**: Interactive documentation and component testing.
- 🛠️ **Scalable**: Uses `class-variance-authority` (CVA) for robust component variants.

## Getting Started

### Prerequisites

- Node.js (v18 or later)
- npm or yarn

### Installation

1. Clear some disk space if necessary (the project requires ~300MB for `node_modules`).
2. Install dependencies:
   ```bash
   npm install
   ```

### Development

Run the development server:
```bash
npm run dev
```

### Documentation (Storybook)

View the components in Storybook:
```bash
npm run storybook
```

## Project Structure

```text
├── .storybook/          # Storybook configuration
├── src/
│   ├── components/      # UI components
│   │   └── ui/          # Atomic components (Button, Input, etc.)
│   ├── lib/             # Utility functions
│   ├── index.ts         # Main library entry point
│   └── index.css        # Global styles and tailwind config
├── tailwind.config.js   # Tailwind CSS configuration
└── package.json         # Project scripts and dependencies
```

## Adding New Components

1. Create a new file in `src/components/ui/`.
2. Use `cva` for variants.
3. Use `Radix UI` primitives for complex components (Dropdown, Modal, etc.).
4. Add a `.stories.tsx` file to document it.
5. Export it from `src/components/ui/index.ts`.
