# lab2-cicd

Лабораторна робота № 2 «Конвеєр CI/CD. Розширений конвеєр у GitHub Actions», курс «Основи DevOps», АнД-41, варіант 10.

Робочі процеси (`.github/workflows/`):

- `production-pipeline.yml` - test → build (ghcr.io) → deploy-staging → deploy-production (лише main, з ручним затвердженням);
- `matrix.yml` - 3 ОС × Node.js 18/20/21 без Windows + 21 (8 завдань);
- `deploy-template.yml` + `call-deploy.yml` - reusable workflow (workflow_call) і його виклик;
- `conditional.yml` - завдання backend/frontend лише за змін у відповідних каталогах (dorny/paths-filter@v3).

Гілка develop: розгортання у production для неї пропускається (if: github.ref == 'refs/heads/main').
