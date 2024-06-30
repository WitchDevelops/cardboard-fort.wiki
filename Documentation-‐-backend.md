# 1. We are using Supabase to store data.

## Settings
Pet App > Pet App Database

Central EU (Frakfurt) because it was the closest to our location.

Using Postgres for data table(s).

## Secrets
Project url and API key were hidden in `.env.local` file for local development and added as an environment variable in Vercel for deployment.

## Quickstart for Supabase
Read their [docs](https://supabase.com/docs/guides/getting-started/quickstarts/nextjs)

## Schema and usage
### Schema
#### Data table name: `pets_data`
For main pets data, duh.

Name | Format | Type | Description
-- | -- | -- | --
id | uuid | string |  
name | text | string |  
date_of_birth | date | string |  
breed | text | string |  
img | text | string | this will need a separate data storage in the future   
vaccinations | jsonb | json | array of objects  
medicines | jsonb | json | array of objects 
gender | text | string | 'female' or 'male' only  
neutered | boolean | boolean |  
species | text | string |  
bio | text | string

#### CRUD operations syntax

Command | Operaion
-- | -- 
`supabase.insert()` | create
`supabase.from()` | read
`supabase.update()` | update
`supabase.delete()` | delete

All the documentaion is [here (Supabase docs)](https://supabase.com/docs/reference/javascript/select).

# 2. Database schema
https://drawsql.app/teams/i-need-no-team/diagrams/pet-app-db/embed
![drawSQL-image-export-2024-06-30](https://github.com/WitchDevelops/cardboard-fort/assets/112077394/d1e35424-6199-4be8-85d5-678a3b958633)
