
# ⚡ React + TypeScript + Tailwind + Shadcn Starter Kit

A clean, modern React boilerplate configured with:
- 🌀 **Vite** (for blazing-fast development)
- ⚛️ **React 19 + TypeScript**
- 🎨 **TailwindCSS + Shadcn UI**
- 🧠 **Zustand** (state management)
- 🔍 **TanStack React Query** (data fetching)
- 🌙 **Next Themes** (dark/light mode)
- 🧭 **React Router v7**
- 🧼 **ESLint + TypeScript ESLint**
- 💫 **Lucide Icons**, **Sonner Toasts**, and more preconfigured utilities

---

## 🚀 Getting Started (Creating a New Project)

When you want to start a new project using this setup:

### 1️⃣ Install `degit` (one-time setup)

```bash
npm install -g degit
````

### 2️⃣ Create a new project from this starter

```bash
npx degit <your-github-username>/react-starter-kit my-new-app
```

Replace `<your-github-username>` with your actual GitHub username.

**Example:**

```bash
npx degit senibo/react-starter-kit my247reads-frontend
```

### 3️⃣ Install dependencies

```bash
cd my-new-app
npm install
```

### 4️⃣ Start the dev server

```bash
npm run dev
```

Your app should now be running at 👉 [http://localhost:5173](http://localhost:5173)

---

## 🧩 Project Structure

```
.
├── src/
│   ├── components/
│   │   ├── ui/          # Shadcn UI components
│   │   └── shared/      # Custom shared components
│   ├── hooks/           # Custom React hooks
│   ├── lib/             # Utilities (cn, theme helpers, etc.)
│   ├── pages/           # Route pages (if using file-based routing)
│   ├── store/           # Zustand stores
│   ├── styles/          # Tailwind or global CSS
│   ├── main.tsx         # React entry point
│   └── App.tsx          # Root app file
│
├── public/
├── index.html
├── tailwind.config.ts
├── postcss.config.js
├── tsconfig.json
├── vite.config.ts
└── package.json
```

---

## 🧠 Included Tools and Libraries

| Feature          | Package                                                   |
| ---------------- | --------------------------------------------------------- |
| Build Tool       | [Vite](https://vitejs.dev/)                               |
| UI Library       | [Shadcn/UI](https://ui.shadcn.com/)                       |
| Styling          | [TailwindCSS](https://tailwindcss.com/)                   |
| Icons            | [Lucide React](https://lucide.dev/)                       |
| State Management | [Zustand](https://github.com/pmndrs/zustand)              |
| Data Fetching    | [TanStack React Query](https://tanstack.com/query)        |
| Routing          | [React Router v7](https://reactrouter.com/)               |
| Notifications    | [Sonner](https://sonner.emilkowal.ski/)                   |
| Theme            | [Next Themes](https://github.com/pacocoursey/next-themes) |
| Form Utils       | [Shadcn Form + Radix UI]                                  |
| Linting          | [ESLint + TypeScript ESLint](https://eslint.org/)         |

---

## ⚙️ Common Scripts

| Command           | Description              |
| ----------------- | ------------------------ |
| `npm run dev`     | Start development server |
| `npm run build`   | Build for production     |
| `npm run preview` | Preview production build |
| `npm run lint`    | Run ESLint               |

---

## 🧰 Notes

* **Shadcn components** are copied locally — editable, not imported from a library.
* Add new Shadcn components anytime:

  ```bash
  npx shadcn-ui add [component-name]
  ```
* **React Query Devtools** are included; toggle visibility in `main.tsx`.
* **Tailwind**, **clsx**, and **class-variance-authority** are preconfigured for dynamic styling.

---

## 🪄 Keeping the Starter Updated

If you add new tools or improve this setup, just commit and push to GitHub.

Next time you want to use it again, pull the latest version directly:

```bash
npx degit <your-github-username>/react-starter-kit my-new-app
```

---

## 🧡 Credits

Built by **@<your-name>** with 💻 + ☕
Inspired by [shadcn/ui](https://ui.shadcn.com/), [TanStack](https://tanstack.com/), and [Vite](https://vitejs.dev/).
