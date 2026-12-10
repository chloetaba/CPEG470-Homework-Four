# Locker

This repository contains the Locker PHP app in [`Locker/`](Locker/README.md).

## Deploy on Vercel

1. Import this GitHub repository into Vercel and keep the project root set to the repository root.
2. Let Vercel detect the root `Dockerfile`. If needed, choose the **Container** framework preset.
3. Deploy. The container runs the PHP app on Vercel's `PORT`.

The Vercel deployment uses SQLite at `/tmp/locker.db` so it can write to the container filesystem. That filesystem is temporary and instance-local: accounts and vault items can disappear after a restart or differ between instances. **Do not use this deployment to store real secrets.**

For local development and Docker instructions, see [`Locker/README.md`](Locker/README.md).
