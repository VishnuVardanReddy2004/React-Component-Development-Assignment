# 🎨 React Component Development Assignment

Focus Area: **UI Components**  
Tech Stack: **React · TypeScript · TailwindCSS · Storybook**

## 🚀 Components

### 1) InputField
Flexible input with label, helper & error text, states (disabled, invalid, loading), variants (filled, outlined, ghost), sizes (sm, md, lg), optional clear button and password toggle. ARIA labels included.

### 2) DataTable
Tabular display with column sorting, optional single/multi row selection, loading and empty states, accessible checkboxes.

## 📦 Getting Started

```bash
npm install
npm run dev
```

Open http://localhost:5173

### Storybook
```bash
npm run storybook
```
Build:
```bash
npm run build-storybook
```

## ✅ Requirements Checklist
- [x] TypeScript with proper typing
- [x] Responsive design
- [x] Basic accessibility (ARIA)
- [x] Clean, modern Tailwind styling
- [x] Basic tests (Vitest + Testing Library)

## 🧪 Tests
```bash
npm test
```

## 📘 Approach
- **Scalable structure**: `components/` with typed props and isolated logic, `stories/` for documentation, tests for behavior.
- **State handling**: internal UI states with clear class names; components are controlled-friendly.
- **A11y**: ARIA labels, focus rings, keyboard-friendly controls.
- **Styling**: Tailwind utility classes for variants/sizes; minimal custom CSS.

## 🌐 Deployment (Storybook)
- Create a Chromatic account and run:
```bash
npx chromatic --project-token=<your-token>
```
or deploy with Vercel using `npm run build-storybook` and serve `storybook-static/`.

## 📸 Screenshots (optional)
Add GIFs/screenshots to your README to showcase states & interactions.

---

Made for a polished submission — good luck!
