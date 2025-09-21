# One Score — Monorepo


Стек: Next.js (TS) + Supabase (Postgres, Auth, Storage).


## Папки
- `web/` — фронтенд (Next.js, React Query/Zustand тощо)
- `supabase/` — локальна інфраструктура Supabase (CLI, міграції)
- `docs/` — специфікації, нотатки, ADR


## Розробка
- Node: LTS через nvm
- Запуск Docker Desktop обов'язковий для локального Supabase


## Гілки
- `main` — стабільна
- `dev` — інтеграційна
- `feature/<назва>` — окремі фічі


## Коміти
- `type(scope): message`, напр. `chore: init repo`
