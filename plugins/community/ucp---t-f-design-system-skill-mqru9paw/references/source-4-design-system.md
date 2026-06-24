# Local Design Evidence: design-system

Source path: /Users/achalaggarwal/reporting/content-hub/packages/design-system
Read method: local-folder
Local paths discovered: 115
Snapshot files written: 63

## Intake Status

- Local source folder was read through bounded `od tools connectors local-design-context` intake.

## README (README.md)

```md
# `@tandfgroup/design-system`

The Design System library provides fundamental, reusable UI components that serve as building blocks for higher-level
apps. These components are designed to be composable, customisable, and accessible, following T&F design
standards.

**[Live Docs](https://design-system.tandf.dev)**

## Installation

The Design System is published as
a [private package to GitHub Packages](https://github.com/orgs/tandfgroup/packages/npm/package/design-system) and
requires authentication to install.

### Initial Setup

These instructions are required when adding the Design System to your repo for the first time.

1. Setup Tailwind: https://tailwindcss.com/docs/installation
2. Install peer dependencies:
    ```bash
    npm i react react-dom @fontsource-variable/open-sans @fontsource/aleo tw-animate-css
    ```
3. Create/update `.npmrc` in your project root:
    ```npmrc
    @tandfgroup:registry=https://npm.pkg.github.com
    //npm.pkg.github.com/:_authToken=${GITHUB_TOKEN}
    ```
4. Create/update your root level CSS (e.g., `globals.css`):

    ```css
    @import 'tailwindcss';
    @import 'tw-animate-css';
    @import '@fontsource-variable/open-sans';
    @import '@fontsource/aleo/300.css';
    @import '@fontsource/aleo/400.css';
    @import '@fontsource/aleo/600.css';
    @import '@fontsource/aleo/700.css';
    @import '@tandfgroup/design-system/theme.css';

    html {
        scroll-behavior: smooth;
    }

    body {
        font-family: 'Open Sans Variable', sans-serif;
    }
    ```

5. Import your root-level CSS into your root component (e.g., `index.tsx`, `layout.tsx`):
    ```tsx
    import './globals.css';
    ```

If using PostCSS in a monorepo, create/update your app's `postcss.config.mjs`:

```js
import path from 'node:path';
import { fileURLToPath } from 'node:url';

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

export default {
    plugins: {
        '@tailwindcss/postcss': {
            base: path.resolve(__dirname, '../..'), // Points to monorepo root
        },
    },
};
```

### Local Development

These instructions are required to install the Design System locally.

1. Authenticate with GitHub CLI with the `read:packages` scope:
    ```bash
    gh auth login --scopes read:packages
    # OR if already authenticated:
    gh auth refresh --scopes read:packages
    ```
2. Add to she
...
```

## Source Evidence Inventory

### Product docs and manifests

Use these to understand product purpose, dependency stack, scripts, and public naming.

- package.json -> `context/local-code/design-system/files/package.json` (source)

### Brand assets and icons

Preserve source build/runtime paths: files under `build/` should be copied back into root `build/` with their original filenames, while non-build logos, avatars, or wordmarks can be copied into `assets/`. Reflect the preserved files in `preview/brand-assets.html`.

- .storybook/assets/logo.png -> `context/local-code/design-system/files/.storybook/assets/logo.png` (binary asset)

### Theme, tokens, and styling

Extract concrete color, typography, spacing, radius, shadow, and theme-variable values from these files.

- .storybook/theme.ts -> `context/local-code/design-system/files/.storybook/theme.ts` (source)
- DESIGN.md -> `context/local-code/design-system/files/DESIGN.md` (source)
- src/tokens/theme.css -> `context/local-code/design-system/files/src/tokens/theme.css` (source)
- tailwind.config.ts -> `context/local-code/design-system/files/tailwind.config.ts` (source)

### Reusable components

Use these to derive buttons, inputs, cards, dialogs, avatars, selectors, menus, and feedback states.

- src/components/avatar.tsx -> `context/local-code/design-system/files/src/components/avatar.tsx` (source)
- src/components/badge.tsx -> `context/local-code/design-system/files/src/components/badge.tsx` (source)
- src/components/button.tsx -> `context/local-code/design-system/files/src/components/button.tsx` (source)
- src/components/card.tsx -> `context/local-code/design-system/files/src/components/card.tsx` (source)
- src/components/dialog.tsx -> `context/local-code/design-system/files/src/components/dialog.tsx` (source)
- src/components/dropdown-menu.tsx -> `context/local-code/design-system/files/src/components/dropdown-menu.tsx` (source)
- src/components/input.tsx -> `context/local-code/design-system/files/src/components/input.tsx` (source)
- src/components/navigation-menu.tsx -> `context/local-code/design-system/files/src/components/navigation-menu.tsx` (source)
- src/components/table.tsx -> `context/local-code/design-system/files/src/components/table.tsx` (source)
- src/components/tabs.tsx -> `context/local-code/design-system/files/src/components/tabs.tsx` (source)
- src/components/toast.tsx -> `context/local-code/design-system/files/src/components/toast.tsx` (source)
- src/components/ui/avatar.tsx -> `context/local-code/design-system/files/src/components/ui/avatar.tsx` (source)
- src/components/ui/badge.tsx -> `context/local-code/design-system/files/src/components/ui/badge.tsx` (source)
- src/components/ui/button.tsx -> `context/local-code/design-system/files/src/components/ui/button.tsx` (source)
- src/components/ui/card.tsx -> `context/local-code/design-system/files/src/components/ui/card.tsx` (source)
- src/components/ui/dialog.tsx -> `context/local-code/design-system/files/src/components/ui/dialog.tsx` (source)
- src/components/ui/dropdown-menu.tsx -> `context/local-code/design-system/files/src/components/ui/dropdown-menu.tsx` (source)
- src/components/ui/input.tsx -> `context/local-code/design-system/files/src/components/ui/input.tsx` (source)
- src/components/ui/navigation-menu.tsx -> `context/local-code/design-system/files/src/components/ui/navigation-menu.tsx` (source)
- src/components/ui/tabs.tsx -> `context/local-code/design-system/files/src/components/ui/tabs.tsx` (source)
- src/components/accordion.tsx -> `context/local-code/design-system/files/src/components/accordion.tsx` (source)
- src/components/breadcrumb.tsx -> `context/local-code/design-system/files/src/components/breadcrumb.tsx` (source)
- src/components/button-group.tsx -> `context/local-code/design-system/files/src/components/button-group.tsx` (source)
- src/components/checkbox.tsx -> `context/local-code/design-system/files/src/components/checkbox.tsx` (source)
- src/components/chip.tsx -> `context/local-code/design-system/files/src/components/chip.tsx` (source)
- src/components/dropdown.tsx -> `context/local-code/design-system/files/src/components/dropdown.tsx` (source)
- src/components/label.tsx -> `context/local-code/design-system/files/src/components/label.tsx` (source)
- src/components/link.tsx -> `context/local-code/design-system/files/src/components/link.tsx` (source)
- src/components/pagination.tsx -> `context/local-code/design-system/files/src/components/pagination.tsx` (source)
- src/components/popover.tsx -> `context/local-code/design-system/files/src/components/popover.tsx` (source)
- src/components/radio-group.tsx -> `context/local-code/design-system/files/src/components/radio-group.tsx` (source)
- src/components/select.tsx -> `context/local-code/design-system/files/src/components/select.tsx` (source)
- src/components/spinner.tsx -> `context/local-code/design-system/files/src/components/spinner.tsx` (source)
- src/components/stepper.tsx -> `context/local-code/design-system/files/src/components/stepper.tsx` (source)
- src/components/switch.tsx -> `context/local-code/design-system/files/src/components/switch.tsx` (source)
- src/components/tab-bar.tsx -> `context/local-code/design-system/files/src/components/tab-bar.tsx` (source)
- src/components/tooltip.tsx -> `context/local-code/design-system/files/src/components/tooltip.tsx` (source)
- src/components/ui/accordion.tsx -> `context/local-code/design-system/files/src/components/ui/accordion.tsx` (source)
- src/components/ui/breadcrumb.tsx -> `context/local-code/design-system/files/src/components/ui/breadcrumb.tsx` (source)
- src/components/ui/button-group.tsx -> `context/local-code/design-system/files/src/components/ui/button-group.tsx` (source)
- src/components/ui/checkbox.tsx -> `context/local-code/design-system/files/src/components/ui/checkbox.tsx` (source)
- src/components/ui/label.tsx -> `context/local-code/design-system/files/src/components/ui/label.tsx` (source)
- src/components/ui/pagination.tsx -> `context/local-code/design-system/files/src/components/ui/pagination.tsx` (source)
- src/components/ui/popover.tsx -> `context/local-code/design-system/files/src/components/ui/popover.tsx` (source)
- src/components/ui/radio-group.tsx -> `context/local-code/design-system/files/src/components/ui/radio-group.tsx` (source)
- src/components/ui/select.tsx -> `context/local-code/design-system/files/src/components/ui/select.tsx` (source)
- src/components/ui/sonner.tsx -> `context/local-code/design-system/files/src/components/ui/sonner.tsx` (source)
- src/components/ui/spinner.tsx -> `context/local-code/design-system/files/src/components/ui/spinner.tsx` (source)
- src/components/ui/switch.tsx -> `context/local-code/design-system/files/src/components/ui/switch.tsx` (source)
- src/components/ui/tooltip.tsx -> `context/local-code/design-system/files/src/components/ui/tooltip.tsx` (source)
- src/stories/components/accordion.stories.tsx -> `context/local-code/design-system/files/src/stories/components/accordion.stories.tsx` (source)
- src/stories/components/avatar.stories.tsx -> `context/local-code/design-system/files/src/stories/components/avatar.stories.tsx` (source)
- src/stories/components/badge.stories.tsx -> `context/local-code/design-system/files/src/stories/components/badge.stories.tsx` (source)
- src/stories/components/breadcrumb.stories.tsx -> `context/local-code/design-system/files/src/stories/components/breadcrumb.stories.tsx` (source)
- src/stories/components/button-group.stories.tsx -> `context/local-code/design-system/files/src/stories/components/button-group.stories.tsx` (source)
- src/stories/components/button.stories.tsx -> `context/local-code/design-system/files/src/stories/components/button.stories.tsx` (source)
- src/stories/components/card.stories.tsx -> `context/local-code/design-system/files/src/stories/components/card.stories.tsx` (source)


## Files Inspected

- .storybook/assets/logo.png -> `context/local-code/design-system/files/.storybook/assets/logo.png` (7311 bytes, local-folder, binary asset)
- src/components/avatar.tsx -> `context/local-code/design-system/files/src/components/avatar.tsx` (50 bytes, local-folder)
- src/components/badge.tsx -> `context/local-code/design-system/files/src/components/badge.tsx` (82 bytes, local-folder)
- src/components/button.tsx -> `context/local-code/design-system/files/src/components/button.tsx` (84 bytes, local-folder)
- src/components/card.tsx -> `context/local-code/design-system/files/src/components/card.tsx` (2421 bytes, local-folder)
- src/components/dialog.tsx -> `context/local-code/design-system/files/src/components/dialog.tsx` (157 bytes, local-folder)
- src/components/dropdown-menu.tsx -> `context/local-code/design-system/files/src/components/dropdown-menu.tsx` (2917 bytes, local-folder)
- src/components/input.tsx -> `context/local-code/design-system/files/src/components/input.tsx` (48 bytes, local-folder)
- src/components/navigation-menu.tsx -> `context/local-code/design-system/files/src/components/navigation-menu.tsx` (2432 bytes, local-folder)
- src/components/table.tsx -> `context/local-code/design-system/files/src/components/table.tsx` (1773 bytes, local-folder)
- src/components/tabs.tsx -> `context/local-code/design-system/files/src/components/tabs.tsx` (674 bytes, local-folder)
- src/components/toast.tsx -> `context/local-code/design-system/files/src/components/toast.tsx` (2747 bytes, local-folder)
- src/components/ui/avatar.tsx -> `context/local-code/design-system/files/src/components/ui/avatar.tsx` (536 bytes, local-folder)
- src/components/ui/badge.tsx -> `context/local-code/design-system/files/src/components/ui/badge.tsx` (4134 bytes, local-folder)
- src/components/ui/button.tsx -> `context/local-code/design-system/files/src/components/ui/button.tsx` (4094 bytes, local-folder)
- src/components/ui/card.tsx -> `context/local-code/design-system/files/src/components/ui/card.tsx` (1659 bytes, local-folder)
- src/components/ui/dialog.tsx -> `context/local-code/design-system/files/src/components/ui/dialog.tsx` (3628 bytes, local-folder)
- src/components/ui/dropdown-menu.tsx -> `context/local-code/design-system/files/src/components/ui/dropdown-menu.tsx` (8598 bytes, local-folder)
- src/components/ui/input.tsx -> `context/local-code/design-system/files/src/components/ui/input.tsx` (768 bytes, local-folder)
- src/components/ui/navigation-menu.tsx -> `context/local-code/design-system/files/src/components/ui/navigation-menu.tsx` (5140 bytes, local-folder)
- src/components/ui/tabs.tsx -> `context/local-code/design-system/files/src/components/ui/tabs.tsx` (1680 bytes, local-folder)
- .storybook/theme.ts -> `context/local-code/design-system/files/.storybook/theme.ts` (575 bytes, local-folder)
- DESIGN.md -> `context/local-code/design-system/files/DESIGN.md` (26756 bytes, local-folder)
- package.json -> `context/local-code/design-system/files/package.json` (3275 bytes, local-folder)
- src/tokens/theme.css -> `context/local-code/design-system/files/src/tokens/theme.css` (9557 bytes, local-folder)
- tailwind.config.ts -> `context/local-code/design-system/files/tailwind.config.ts` (130 bytes, local-folder)
- src/components/accordion.tsx -> `context/local-code/design-system/files/src/components/accordion.tsx` (2732 bytes, local-folder)
- src/components/breadcrumb.tsx -> `context/local-code/design-system/files/src/components/breadcrumb.tsx` (192 bytes, local-folder)
- src/components/button-group.tsx -> `context/local-code/design-system/files/src/components/button-group.tsx` (196 bytes, local-folder)
- src/components/checkbox.tsx -> `context/local-code/design-system/files/src/components/checkbox.tsx` (54 bytes, local-folder)
- src/components/chip.tsx -> `context/local-code/design-system/files/src/components/chip.tsx` (1111 bytes, local-folder)
- src/components/dropdown.tsx -> `context/local-code/design-system/files/src/components/dropdown.tsx` (1844 bytes, local-folder)
- src/components/label.tsx -> `context/local-code/design-system/files/src/components/label.tsx` (48 bytes, local-folder)
- src/components/link.tsx -> `context/local-code/design-system/files/src/components/link.tsx` (1058 bytes, local-folder)
- src/components/pagination.tsx -> `context/local-code/design-system/files/src/components/pagination.tsx` (963 bytes, local-folder)
- src/components/popover.tsx -> `context/local-code/design-system/files/src/components/popover.tsx` (2316 bytes, local-folder)
- src/components/radio-group.tsx -> `context/local-code/design-system/files/src/components/radio-group.tsx` (75 bytes, local-folder)
- src/components/select.tsx -> `context/local-code/design-system/files/src/components/select.tsx` (4184 bytes, local-folder)
- src/components/spinner.tsx -> `context/local-code/design-system/files/src/components/spinner.tsx` (246 bytes, local-folder)
- src/components/stepper.tsx -> `context/local-code/design-system/files/src/components/stepper.tsx` (6774 bytes, local-folder)
- src/components/switch.tsx -> `context/local-code/design-system/files/src/components/switch.tsx` (50 bytes, local-folder)
- src/components/tab-bar.tsx -> `context/local-code/design-system/files/src/components/tab-bar.tsx` (2195 bytes, local-folder)
- src/components/tooltip.tsx -> `context/local-code/design-system/files/src/components/tooltip.tsx` (115 bytes, local-folder)
- src/components/ui/accordion.tsx -> `context/local-code/design-system/files/src/components/ui/accordion.tsx` (2189 bytes, local-folder)
- src/components/ui/breadcrumb.tsx -> `context/local-code/design-system/files/src/components/ui/breadcrumb.tsx` (3105 bytes, local-folder)
- src/components/ui/button-group.tsx -> `context/local-code/design-system/files/src/components/ui/button-group.tsx` (2189 bytes, local-folder)
- src/components/ui/checkbox.tsx -> `context/local-code/design-system/files/src/components/ui/checkbox.tsx` (1176 bytes, local-folder)
- src/components/ui/label.tsx -> `context/local-code/design-system/files/src/components/ui/label.tsx` (564 bytes, local-folder)
- src/components/ui/pagination.tsx -> `context/local-code/design-system/files/src/components/ui/pagination.tsx` (2544 bytes, local-folder)
- src/components/ui/popover.tsx -> `context/local-code/design-system/files/src/components/ui/popover.tsx` (1462 bytes, local-folder)
- src/components/ui/radio-group.tsx -> `context/local-code/design-system/files/src/components/ui/radio-group.tsx` (1450 bytes, local-folder)
- src/components/ui/select.tsx -> `context/local-code/design-system/files/src/components/ui/select.tsx` (6009 bytes, local-folder)
- src/components/ui/sonner.tsx -> `context/local-code/design-system/files/src/components/ui/sonner.tsx` (156 bytes, local-folder)
- src/components/ui/spinner.tsx -> `context/local-code/design-system/files/src/components/ui/spinner.tsx` (318 bytes, local-folder)
- src/components/ui/switch.tsx -> `context/local-code/design-system/files/src/components/ui/switch.tsx` (1141 bytes, local-folder)
- src/components/ui/tooltip.tsx -> `context/local-code/design-system/files/src/components/ui/tooltip.tsx` (1636 bytes, local-folder)
- src/stories/components/accordion.stories.tsx -> `context/local-code/design-system/files/src/stories/components/accordion.stories.tsx` (35945 bytes, local-folder)
- src/stories/components/avatar.stories.tsx -> `context/local-code/design-system/files/src/stories/components/avatar.stories.tsx` (1639 bytes, local-folder)
- src/stories/components/badge.stories.tsx -> `context/local-code/design-system/files/src/stories/components/badge.stories.tsx` (11631 bytes, local-folder)
- src/stories/components/breadcrumb.stories.tsx -> `context/local-code/design-system/files/src/stories/components/breadcrumb.stories.tsx` (9350 bytes, local-folder)
- src/stories/components/button-group.stories.tsx -> `context/local-code/design-system/files/src/stories/components/button-group.stories.tsx` (18233 bytes, local-folder)
- src/stories/components/button.stories.tsx -> `context/local-code/design-system/files/src/stories/components/button.stories.tsx` (26775 bytes, local-folder)
- src/stories/components/card.stories.tsx -> `context/local-code/design-system/files/src/stories/components/card.stories.tsx` (9011 bytes, local-folder)

## Binary Assets Preserved

- .storybook/assets/logo.png -> `context/local-code/design-system/files/.storybook/assets/logo.png`

## Design-Relevant Excerpts

### src/components/avatar.tsx

```tsx
export { Avatar } from '../components/ui/avatar';

```

### src/components/badge.tsx

```tsx
export { Badge } from './ui/badge';
export type { BadgeProps } from './ui/badge';

```

### src/components/button.tsx

```tsx
export { Button, buttonVariants, type ButtonProps } from '../components/ui/button';

```

### src/components/card.tsx

```tsx
import { ComponentProps, ComponentRef, forwardRef } from 'react';
import {
    Card as BaseCard,
    CardContent as BaseCardContent,
    CardDescription as BaseCardDescription,
    CardFooter as BaseCardFooter,
    CardHeader as BaseCardHeader,
    CardTitle as BaseCardTitle,
} from '../components/ui/card';
import { cn } from '../lib/utils';

export const Card = forwardRef<ComponentRef<typeof BaseCard>, ComponentProps<typeof BaseCard>>(
    ({ className, ...props }, ref) => (
        <BaseCard
            ref={ref}
            className={cn(
                'border-border-base flex flex-col gap-4 rounded-xl border bg-white p-8 shadow-none',
                className
            )}
            {...props}
        />
    )
);

Card.displayName = 'Card';

export const CardHeader = forwardRef<ComponentRef<typeof BaseCardHeader>, ComponentProps<typeof BaseCardHeader>>(
    ({ className, ...props }, ref) => <BaseCardHeader ref={ref} className={cn('p-0', className)} {...props} />
);

CardHeader.displayName = 'CardHeader';

export const CardTitle = forwardRef<ComponentRef<typeof BaseCardTitle>, ComponentProps<typeof BaseCardTitle>>(
    ({ className, ...props }, ref) => (
        <BaseCardTitle
            ref={ref}
            className={cn(
                'font-secondary text-text-fg-brand-default text-xl leading-7 font-bold tracking-wider',
                className
            )}
            {...props}
        />
    )
);

CardTitle.displayName = 'CardTitle';

export const CardDescription = forwardRef<
    ComponentRef<typeof BaseCardDescription>,
    ComponentProps<typeof BaseCardDescription>
>(({ className, ...props }, ref) => (
    <BaseCardDescription
        ref={ref}
        className={cn('font-primary text-text-body text-lg leading-7 tracking-normal', className)}
        {...props}
    />
));

CardDescription.displayName = 'CardDescription';

export const CardContent = forwardRef<ComponentRef<typeof BaseCardContent>, ComponentProps<typeof BaseCardContent>>(
    ({ className, ...props }, ref) => <BaseCardContent ref={ref} className={cn('p-0', className)} {...props} />
);

CardContent.displayName = 'CardContent';

export const CardFooter = forwardRef<ComponentRef<typeof BaseCardFooter>, ComponentProps<typeof BaseCardFooter>>(
    ({ className, ...props }, ref) => <BaseCardFooter ref={ref} className={cn('p-0', className)} {...props} />
);

CardFooter.display
...
```

### src/components/dialog.tsx

```tsx
export {
    Dialog,
    DialogContent,
    DialogDescription,
    DialogFooter,
    DialogHeader,
    DialogTitle,
    DialogTrigger,
} from './ui/dialog';

```

### src/components/dropdown-menu.tsx

```tsx
import {
    DropdownMenu as DropdownMenuBase,
    DropdownMenuTrigger as DropdownMenuTriggerBase,
    DropdownMenuContent as DropdownMenuContentBase,
    DropdownMenuItem as DropdownMenuItemBase,
    DropdownMenuRadioItem as DropdownMenuRadioItemBase,
    DropdownMenuLabel as DropdownMenuLabelBase,
    DropdownMenuSeparator as DropdownMenuSeparatorBase,
    DropdownMenuShortcut as DropdownMenuShortcutBase,
    DropdownMenuGroup as DropdownMenuGroupBase,
    DropdownMenuPortal as DropdownMenuPortalBase,
    DropdownMenuSub as DropdownMenuSubBase,
    DropdownMenuSubContent as DropdownMenuSubContentBase,
    DropdownMenuSubTrigger as DropdownMenuSubTriggerBase,
    DropdownMenuRadioGroup as DropdownMenuRadioGroupBase,
} from './ui/dropdown-menu';
import DropdownMenuCheckboxItemBase from './ui/dropdown-menu';

/** @deprecated Use `Dropdown` from `./dropdown` instead. Will be removed in v1.0.0. */
export const DropdownMenu = DropdownMenuBase;

/** @deprecated Use `DropdownTrigger` from `./dropdown` instead. Will be removed in v1.0.0. */
export const DropdownMenuTrigger = DropdownMenuTriggerBase;

/** @deprecated Use `DropdownContent` from `./dropdown` instead. Will be removed in v1.0.0. */
export const DropdownMenuContent = DropdownMenuContentBase;

/** @deprecated Use `DropdownItem` from `./dropdown` instead. Will be removed in v1.0.0. */
export const DropdownMenuItem = DropdownMenuItemBase;

/** @deprecated Use `DropdownLabel` from `./dropdown` instead. Will be removed in v1.0.0. */
export const DropdownMenuLabel = DropdownMenuLabelBase;

/** @deprecated Use `./dropdown` instead. Will be removed in v1.0.0. */
export const DropdownMenuRadioItem = DropdownMenuRadioItemBase;

/** @deprecated Use `./dropdown` instead. Will be removed in v1.0.0. */
export const DropdownMenuSeparator = DropdownMenuSeparatorBase;

/** @deprecated Use `./dropdown` instead. Will be removed in v1.0.0. */
export const DropdownMenuShortcut = DropdownMenuShortcutBase;

/** @deprecated Use `./dropdown` instead. Will be removed in v1.0.0. */
export const DropdownMenuGroup = DropdownMenuGroupBase;

/** @deprecated Use `./dropdown` instead. Will be removed in v1.0.0. */
export const DropdownMenuPortal = DropdownMenuPortalBase;

/** @deprecated Use `./dropdown` instead. Will be removed in v1.0.0. */
export const DropdownMenuSub = DropdownMenuSubBase;

/** @deprecated Use `./dropdown` instead. 
...
```

### src/components/input.tsx

```tsx
export { Input } from '../components/ui/input';

```

### src/components/navigation-menu.tsx

```tsx
'use client';
import { ComponentPropsWithoutRef, ComponentRef, createContext, forwardRef, useContext, useState } from 'react';
import { X } from 'lucide-react';
import {
    NavigationMenu as NavigationMenuBase,
    NavigationMenuContent,
    NavigationMenuIndicator,
    NavigationMenuItem,
    NavigationMenuLink,
    NavigationMenuList,
    NavigationMenuTrigger,
    navigationMenuTriggerStyle,
    NavigationMenuViewport,
} from '../components/ui/navigation-menu';
import { Button } from './ui/button';
import { cn } from '../lib/utils';

export {
    navigationMenuTriggerStyle,
    NavigationMenuContent,
    NavigationMenuIndicator,
    NavigationMenuItem,
    NavigationMenuList,
    NavigationMenuTrigger,
    NavigationMenuViewport,
    NavigationMenuLink,
};

const NavigationMenuContext = createContext<{ onClose: () => void }>({ onClose: () => {} });

export const NavigationMenu = forwardRef<
    ComponentRef<typeof NavigationMenuBase>,
    ComponentPropsWithoutRef<typeof NavigationMenuBase>
>(({ value: valueProp, onValueChange, ...props }, ref) => {
    const [value, setValue] = useState(valueProp ?? '');

    const handleValueChange = (newValue: string) => {
        setValue(newValue);
        onValueChange?.(newValue);
    };

    return (
        <NavigationMenuContext.Provider value={{ onClose: () => handleValueChange('') }}>
            <NavigationMenuBase ref={ref} value={value} onValueChange={handleValueChange} {...props} />
        </NavigationMenuContext.Provider>
    );
});

NavigationMenu.displayName = 'NavigationMenu';

export const NavigationMenuClose = forwardRef<HTMLButtonElement, ComponentPropsWithoutRef<typeof Button>>(
    ({ className, onClick, ...props }, ref) => {
        const { onClose } = useContext(NavigationMenuContext);

        return (
            <Button
                ref={ref}
                aria-label="Close"
                variant="outline"
                size="lg"
                className={cn('border-none', className)}
                onClick={event => {
                    onClick?.(event);
                    onClose();
                }}
                {...props}
            >
                <X className="h-5 w-5" />
            </Button>
        );
    }
);

NavigationMenuClose.displayName = 'NavigationMenuClose';

export const useNavigationMenuClose = () => {
    const { onClose } = useContext(NavigationMenuC
...
```

### src/components/table.tsx

```tsx
import type { ComponentProps } from 'react';
import { cn } from '../lib/utils';

export const Table = ({ children, className, ...props }: ComponentProps<'table'>) => (
    <div className={cn('border-tertiary overflow-hidden rounded-lg border', className)}>
        <table className="w-full border-collapse" {...props}>
            {children}
        </table>
    </div>
);

export const TableHead = ({ children, className, ...props }: ComponentProps<'thead'>) => (
    <thead className={cn('bg-secondary', className)} {...props}>
        {children}
    </thead>
);

export const TableRow = ({ children, className, ...props }: ComponentProps<'tr'>) => (
    <tr className={cn('even:bg-muted m-0 p-0', className)} {...props}>
        {children}
    </tr>
);

export const TableHeader = ({ children, className, ...props }: ComponentProps<'th'>) => (
    <th
        className={cn(
            'border-tertiary border-b px-3 py-5 text-left text-lg leading-6 font-semibold tracking-normal text-black not-last:border-r [[align=center]]:text-center [[align=right]]:text-right',
            className
        )}
        {...props}
    >
        {children}
    </th>
);

export const TableBody = ({ children, className, ...props }: ComponentProps<'tbody'>) => (
    <tbody className={cn('[&_tr:last-child_td]:border-b-0', className)} {...props}>
        {children}
    </tbody>
);

export const TableData = ({ children, className, ...props }: ComponentProps<'td'>) => (
    <td
        className={cn(
            'border-tertiary border-b px-3 py-5 text-left text-lg leading-7 font-normal tracking-normal text-black not-last:border-r [[align=center]]:text-center [[align=right]]:text-right',
            className
        )}
        {...props}
    >
        {children}
    </td>
);

```

### src/components/tabs.tsx

```tsx
import {
    Tabs as TabsBase,
    TabsList as TabsListBase,
    TabsTrigger as TabsTriggerBase,
    TabsContent as TabsContentBase,
} from '../components/ui/tabs';

/** @deprecated Use `TabBar` from `./tab-bar` instead. Will be removed in v1.0.0. */
export const Tabs = TabsBase;

/** @deprecated Use `TabList` from `./tab-bar` instead. Will be removed in v1.0.0. */
export const TabsList = TabsListBase;

/** @deprecated Use `TabTrigger` from `./tab-bar` instead. Will be removed in v1.0.0. */
export const TabsTrigger = TabsTriggerBase;

/** @deprecated Use `TabContent` from `./tab-bar` instead. Will be removed in v1.0.0. */
export const TabsContent = TabsContentBase;

```

### src/components/toast.tsx

```tsx
import { toast as baseToast } from 'sonner';
import { cva, type VariantProps } from 'class-variance-authority';
import { TypographyParagraph } from '../typographies/typography-paragraphs';
import { X } from 'lucide-react';
import { Button } from './button';

export { Toaster } from '../components/ui/sonner';

type ToastVariants = {
    default: string;
    success: string;
    warning: string;
    alert: string;
    /** @deprecated Use `variant="default"` instead. Will be removed in v1.0.0. */
    neutral: string;
    /** @deprecated Use `variant="alert"` instead. Will be removed in v1.0.0. */
    error: string;
};

const toastBodyVariants = cva<{ variant: ToastVariants }>(
    'bg-white flex items-center justify-between gap-2 p-4 w-full min-w-80 border rounded-lg shadow-lg',
    {
        variants: {
            variant: {
                default: 'border-disabled',
                success: 'border-success',
                warning: 'border-warning',
                alert: 'border-alert',
                /** @deprecated Use `variant="default"` instead. Will be removed in v1.0.0. */
                neutral: 'border-disabled',
                /** @deprecated Use `variant="alert"` instead. Will be removed in v1.0.0. */
                error: 'border-alert',
            },
        },
        defaultVariants: {
            variant: 'default',
        },
    }
);

const toastTextVariants = cva<{ variant: ToastVariants }>('flex-1 font-semibold text-sm', {
    variants: {
        variant: {
            default: 'text-body',
            success: 'text-success-dark',
            warning: 'text-warning-dark',
            alert: 'text-alert-dark',
            /** @deprecated Use `variant="default"` instead. Will be removed in v1.0.0. */
            neutral: 'text-body',
            /** @deprecated Use `variant="alert"` instead. Will be removed in v1.0.0. */
            error: 'text-alert-dark',
        },
    },
    defaultVariants: {
        variant: 'default',
    },
});

export interface ToastProps extends VariantProps<typeof toastBodyVariants> {
    id: string | number;
    title: string;
}

const Toast = ({ id, title, variant }: ToastProps) => (
    <div className={toastBodyVariants({ variant })}>
        <TypographyParagraph className={toastTextVariants({ variant })}>{title}</TypographyParagraph>
        <Button
            variant="outline"
            onClick={
...
```

### src/components/ui/avatar.tsx

```tsx
import * as AvatarPrimitive from '@radix-ui/react-avatar';
import type { ComponentProps } from 'react';
import { cn } from '../../lib/utils';

export const Avatar = ({ className, ...props }: ComponentProps<typeof AvatarPrimitive.Root>) => (
    <AvatarPrimitive.Root
        data-slot="avatar"
        className={cn(
            'bg-primary relative flex size-8 h-9 w-9 shrink-0 items-center justify-center overflow-hidden rounded-full font-bold tracking-wider text-white',
            className
        )}
        {...props}
    />
);

```


## Package Files Materialized

- `source_examples/src/components/avatar.tsx`
- `source_examples/src/components/badge.tsx`
- `source_examples/src/components/dropdown-menu.tsx`
- `source_examples/src/components/navigation-menu.tsx`
- `source_examples/src/components/table.tsx`
- `source_examples/src/components/tabs.tsx`

## Next Design-System Work

- Use these local source paths and snapshots as evidence before writing `DESIGN.md`.
- Convert the inventory above into a Claude Design-style package: `README.md`, `SKILL.md`, `colors_and_type.css`, `preview/colors-*`, `preview/typography-specimens.html`, `preview/spacing-*`, `preview/components-*`, `preview/brand-assets.html`, `ui_kits/app/`, and preserved `assets/`, `build/`, or `fonts/` when evidence exists.
- `ui_kits/app/index.html` must be a browser-reviewable component entry: load `../../colors_and_type.css`, load or import at least three files from `ui_kits/app/components/`, and mount the composed UI through ReactDOM/Babel or compiled browser-ready JavaScript. Do not duplicate a static HTML mock when modular component files exist.
- `ui_kits/app/components/App.jsx` (or equivalent app shell) must compose source-backed role components such as Sidebar, AssistantsList, ChatArea, InputBar, and MessageBubble, not merely list their filenames.
- Claude-style UI-kit entry skeleton for direct JSX kits:
  - `<script src="https://unpkg.com/react@18.3.1/umd/react.development.js"></script>`
  - `<script src="https://unpkg.com/react-dom@18.3.1/umd/react-dom.development.js"></script>`
  - `<script src="https://unpkg.com/@babel/standalone@7.29.0/babel.min.js"></script>`
  - `<link rel="stylesheet" href="../../colors_and_type.css">`
  - `<div id="root"></div>`
  - Load role components from `components/*.jsx` with `<script type="text/babel" src="components/ComponentName.jsx"></script>`.
  - Mount with `const { App } = window; const root = ReactDOM.createRoot(document.getElementById("root")); root.render(<App />);`.
- Preserve at least three high-signal source examples outside `context/` under `source_examples/` when reusable component snapshots exist, so future agents can compare generated components against original source structure.
- When a captured asset path begins with `build/`, copy the snapshot back into a root `build/` path with its original filename, such as `context/.../files/build/icon.png` -> `build/icon.png`. Do not satisfy build/runtime icon evidence by only renaming those files into `assets/`.
- Make `preview/brand-assets.html` visibly load preserved asset files from `assets/` or `build/`; do not redraw captured logos/icons as inline placeholders.
- Extract concrete colors, typography, spacing, radius, component behavior, assets, and product tone only when supported by inspected files.
- If evidence is missing or ambiguous, mark that uncertainty instead of inventing tokens.
