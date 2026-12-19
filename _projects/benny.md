---
title: Benny, AI Campus Assistant
kind: AI chatbot · In progress
year: 2026
order: 3
featured: true
summary: A retrieval-based AI assistant for Dickinson College that answers questions across 25+ areas of campus life using live campus data, built with the CIO office after placing as a finalist in Dickinson's Innovation Competition.
stack: [Python, LLM retrieval (RAG), Web scraping, GitHub Actions, Microsoft SSO]
---

## Overview
Benny is a retrieval-based AI assistant that answers Dickinson-specific student questions across 25+ areas of campus life. I'm building it with a student team as an AI Software Developer with Devil Labs. The project started as a finalist in Dickinson's Innovation Competition and is now being developed with the college's CIO office for a campus launch.

## Problem
General-purpose chatbots don't know the details of a specific campus, so they give vague or wrong answers about things like offices, services, policies, and schedules. Students need answers grounded in their own college's current information.

## What I'm Building
- **Live campus data:** dining menus, course search, shuttle times, and the academic calendar, kept current by scheduled GitHub Actions jobs
- **Retrieval pipeline:** scrapers that turn scattered campus web pages into structured data the assistant can draw on
- **Quality checks:** automated tests and stress tests that measure answer quality
- **Production readiness:** Microsoft single sign-on for Dickinson accounts, streaming responses, and a mobile-friendly interface
- **Admin dashboard:** tracks cost per question and errors so the team can monitor the assistant after launch

## What I've Learned So Far
How much of a chatbot's usefulness comes from the data behind it: clean, current, well-structured source data matters as much as the model. Building for a real launch also means thinking about authentication, cost, and monitoring, not just answers.
