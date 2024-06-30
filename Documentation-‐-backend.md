# 1. We are using Supabase to store data.

## Settings
Pet App > Pet App Database

Central EU (Frakfurt) because it was the closest to our location.

Using Postgres for data table(s).

## Secrets
Project url and API key were hidden in `.env.local` file for local development and added as an environment variable in Vercel for deployment.

## Quickstart for Supabase
Read their [docs](https://supabase.com/docs/guides/getting-started/quickstarts/nextjs)

## Usage

#### CRUD operations syntax

Command | Operation
-- | -- 
`supabase.insert()` | create
`supabase.from()` | read
`supabase.update()` | update
`supabase.delete()` | delete

All the documentaion is [here (Supabase docs)](https://supabase.com/docs/reference/javascript/select).

# 2. Database schema
https://drawsql.app/teams/i-need-no-team/diagrams/pet-app-db/embed
![drawSQL-image-export-2024-06-30](https://github.com/WitchDevelops/cardboard-fort/assets/112077394/d1e35424-6199-4be8-85d5-678a3b958633)
