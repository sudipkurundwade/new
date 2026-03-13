# Frontend Development Guide

## 🎨 Design System & Theme

### Color Palette (from index.css)
The application uses a comprehensive color system with light/dark theme support:

#### Light Theme Colors
- **Primary**: `oklch(0.205 0 0)` - Dark gray for primary actions
- **Background**: `oklch(1 0 0)` - Pure white
- **Foreground**: `oklch(0.145 0 0)` - Dark text
- **Card**: `oklch(1 0 0)` - White card backgrounds
- **Secondary**: `oklch(0.97 0 0)` - Light gray for secondary elements
- **Muted**: `oklch(0.97 0 0)` - Subtle gray for disabled states
- **Accent**: `oklch(0.97 0 0)` - Accent backgrounds
- **Destructive**: `oklch(0.577 0.245 27.325)` - Red for destructive actions
- **Border**: `oklch(0.922 0 0)` - Light borders
- **Input**: `oklch(0.922 0 0)` - Input field backgrounds

#### Dark Theme Colors
- **Primary**: `oklch(0.922 0 0)` - Light gray for primary actions
- **Background**: `oklch(0.145 0 0)` - Dark background
- **Foreground**: `oklch(0.985 0 0)` - Light text
- **Card**: `oklch(0.205 0 0)` - Dark card backgrounds
- **Secondary**: `oklch(0.269 0 0)` - Medium gray for secondary elements
- **Muted**: `oklch(0.269 0 0)` - Subtle gray for disabled states
- **Accent**: `oklch(0.269 0 0)` - Accent backgrounds
- **Destructive**: `oklch(0.704 0.191 22.216)` - Red for destructive actions
- **Border**: `oklch(1 0 0 / 10%)` - Subtle borders
- **Input**: `oklch(1 0 0 / 15%)` - Input field backgrounds

#### Sidebar-Specific Colors
- **Sidebar**: `oklch(0.985 0 0)` (light) / `oklch(0.205 0 0)` (dark)
- **Sidebar-Foreground**: `oklch(0.145 0 0)` (light) / `oklch(0.985 0 0)` (dark)
- **Sidebar-Primary**: `oklch(0.205 0 0)` (light) / `oklch(0.488 0.243 264.376)` (dark)
- **Sidebar-Accent**: `oklch(0.97 0 0)` (light) / `oklch(0.269 0 0)` (dark)

### Border Radius
- **Base Radius**: `0.625rem` (10px)
- **Sm**: `calc(var(--radius) - 4px)` - 6px
- **Md**: `calc(var(--radius) - 2px)` - 8px
- **Lg**: `var(--radius)` - 10px
- **Xl**: `calc(var(--radius) + 4px)` - 14px
- **2xl**: `calc(var(--radius) + 8px)` - 18px

## 🧩 Component Guidelines

### Mandatory Requirements
1. **Use shadcn/ui components for ALL UI elements**
2. **Import components using MCP server if not present in project**
3. **Ensure all components support dark/light theme**
4. **Maintain consistent design with app-sidebar**

### Design Consistency Rules
- Follow the same spacing patterns as app-sidebar (p-2, p-4, gap-2, gap-4)
- Use consistent icon sizes (size-4, size-5, size-8)
- apply proper hover states and transitions
- Use semantic color tokens (bg-primary, text-muted-foreground, etc.)

## 🚀 Development Prompt Template

### For Creating New Frontend Pages

```
Create a [PAGE_NAME] page with the following requirements:

1. **UI Components**: Use ONLY shadcn/ui components. If any component is not present in the project, import it using the MCP server.

2. **Theme Support**: Ensure all components support both dark and light themes using the established color palette:
   - Light theme: Primary colors use oklch(0.205 0 0), backgrounds use oklch(1 0 0)
   - Dark theme: Primary colors use oklch(0.922 0 0), backgrounds use oklch(0.145 0 0)

3. **Design Consistency**: Match the design patterns from app_sidebar.tsx:
   - Use consistent spacing (p-2, p-4, gap-2, gap-4)
   - apply consistent border radius (var(--radius) = 0.625rem)
   - Use semantic color tokens (bg-background, text-foreground, border-border, etc.)
   - Follow the same typography patterns (text-sm, font-semibold, text-muted-foreground)

4. **Layout Structure**: 
   - Use proper semantic HTML5 elements
   - Implement responsive design with Tailwind CSS
   - Ensure proper accessibility with ARIA labels

5. **Component Requirements**:
   - All interactive elements must have hover/focus states
   - Use consistent icon sizing (size-4 for small, size-5 for medium, size-8 for large)
   - apply smooth transitions for all interactive elements
   - Use proper loading states and error handling

6. **Color Usage**:
   - Primary actions: bg-primary text-primary-foreground
   - Secondary actions: bg-secondary text-secondary-foreground
   - Destructive actions: bg-destructive text-destructive-foreground
   - Muted elements: bg-muted text-muted-foreground
   - Borders: border-border
   - Cards: bg-card text-card-foreground border-border

7. **Import Strategy**:
   - Check if required shadcn components exist in @/components/ui/
   - If not present, use MCP server to import: mcp0_get_add_command_for_items
   - Install components before implementing the page

Please create the page following these exact specifications and ensure it integrates seamlessly with the existing app-sidebar layout.
```

## 📦 Available shadcn Components

### Commonly Used Components
- Button, Card, Input, Label, Select, Textarea
- Dialog, Dropdown Menu, Sheet, Tooltip
- Badge, Avatar, Progress, Skeleton
- Table, Tabs, Accordion, Alert
- Form, Checkbox, Radio Group, Switch
- Navigation Menu, Sidebar, Separator
- Popover, Command, Scroll Area

### Custom Components (from app_sidebar)
- ThemeTogglerButton
- Custom Sidebar components
- Lord Icon integration with dark mode support

## 🎯 Implementation Checklist

### Before Starting
- [ ] Check if all required shadcn components are installed
- [ ] Import missing components using MCP server
- [ ] Review app_sidebar.tsx for design patterns
- [ ] Understand the color palette from index.css

### During Development
- [ ] Use semantic color tokens only
- [ ] apply consistent spacing and typography
- [ ] Implement proper dark/light theme support
- [ ] Add hover/focus states for all interactive elements
- [ ] Use proper border radius values

### After Implementation
- [ ] Test in both light and dark themes
- [ ] Verify responsive design
- [ ] Check accessibility compliance
- [ ] Ensure design consistency with app-sidebar
- [ ] Test all interactive states

## 🔧 MCP Server Commands

### Import Components
```bash
# Get add command for missing components
mcp0_get_add_command_for_items(['@shadcn/button', '@shadcn/card', '@shadcn/input'])
```

### Search Components
```bash
# Search for specific components
mcp0_search_items_in_registries(['@shadcn'], 'dialog')
```

### View Component Examples
```bash
# Get usage examples
mcp0_get_item_examples_from_registries(['@shadcn'], 'button-demo')
```

## 📁 File Structure

```
src/
├── components/
│   ├── ui/                 # shadcn/ui components
│   ├── animate-ui/         # Custom animated components
│   └── app_sidebar.tsx     # Reference design
├── pages/                  # Page components
├── context/               # React contexts
├── constants/             # app constants
└── styles/
    └── index.css          # Color palette and theme
```

## 🎨 Design Inspiration

The design follows a modern, clean aesthetic inspired by:
- **Minimalist Interface**: Clean lines, proper spacing, subtle shadows
- **Consistent Typography**: Clear hierarchy with appropriate font weights
- **Smooth Interactions**: Thoughtful transitions and micro-animations
- **Accessibility First**: High contrast ratios, clear focus states
- **Responsive Design**: Mobile-first approach with proper breakpoints

## 📞 Support

For any questions or issues:
1. Check this guide first
2. Review app_sidebar.tsx for reference
3. Use MCP server to import missing components
4. Test thoroughly in both themes

---

**Remember**: Consistency is key. Every new component should feel like it belongs in the existing design system!
