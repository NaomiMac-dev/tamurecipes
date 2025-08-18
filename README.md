# TamuRecipes: Kenyan-Inspired Recipe Finder

## Overview
TamuRecipes helps users discover recipes by dish name with a focus on Kenyan-inspired meals and locally available ingredients. Data is fetched from TheMealDB.

## Features
- Search by dish name
- Recipe list: image, title, category, cuisine
- Recipe details: ingredients, instructions, YouTube video, source link
- Mobile-first UI with Tailwind CSS

## Stretch Goals
- Favorites (localStorage)
- Shopping List with quantities and print
- Browse by Categories
- Dark Mode

## Tech Stack
React (Vite), Tailwind CSS, TheMealDB API, GitHub, Vercel or Netlify

## API Examples
Search by name:  
`https://www.themealdb.com/api/json/v1/1/search.php?s=Arrabiata`  
Lookup by id:  
`https://www.themealdb.com/api/json/v1/1/lookup.php?i=52772`

## Getting Started
```bash
npm install
npm run dev
