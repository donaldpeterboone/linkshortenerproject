# UI Components

## Overview

This application uses [shadcn/ui](https://ui.shadcn.com/) exclusively for all UI components. Custom components should **never** be created when a shadcn/ui alternative exists.

## Core Principles

1. **shadcn/ui First** - Always use shadcn/ui components for UI elements
2. **No Custom Components** - Do not create custom buttons, inputs, cards, dialogs, etc.
3. **Composition** - Build complex UIs by composing shadcn/ui primitives
4. **Consistent Styling** - Rely on shadcn/ui's built-in variants and Tailwind classes

## Available Components

shadcn/ui provides a comprehensive set of components including:

- **Forms**: Button, Input, Label, Textarea, Select, Checkbox, Radio, Switch
- **Layout**: Card, Separator, Tabs, Accordion
- **Overlays**: Dialog, Popover, Dropdown Menu, Sheet, Tooltip
- **Feedback**: Alert, Toast, Badge, Progress
- **Data**: Table, Avatar, Calendar, Date Picker
- **Navigation**: Navigation Menu, Breadcrumb, Pagination

## Installation

Install new shadcn/ui components using:

```bash
npx shadcn@latest add [component-name]
```

Example:
```bash
npx shadcn@latest add button
npx shadcn@latest add input
npx shadcn@latest add card
```

## Usage Guidelines

### ✅ Correct

```tsx
import { Button } from "@/components/ui/button"
import { Input } from "@/components/ui/input"
import { Card, CardHeader, CardTitle, CardContent } from "@/components/ui/card"

export function MyComponent() {
  return (
    <Card>
      <CardHeader>
        <CardTitle>Sign In</CardTitle>
      </CardHeader>
      <CardContent>
        <Input type="email" placeholder="Email" />
        <Button>Submit</Button>
      </CardContent>
    </Card>
  )
}
```

### ❌ Incorrect

```tsx
// Never create custom UI components
export function CustomButton({ children }: { children: React.ReactNode }) {
  return (
    <button className="px-4 py-2 bg-blue-500 text-white rounded">
      {children}
    </button>
  )
}
```

## Component Configuration

shadcn/ui components are installed in `/components/ui/` and are configured via `components.json`. The configuration is already set up for this project.

## Styling

- Use shadcn/ui's built-in variants (e.g., `variant="outline"`, `size="lg"`)
- Apply additional Tailwind classes directly to components when needed
- Maintain consistency with the existing design system

## Reference

- [shadcn/ui Documentation](https://ui.shadcn.com/)
- [Browse Components](https://ui.shadcn.com/docs/components)
- [Installation Guide](https://ui.shadcn.com/docs/installation)
