# AI Interactive Fiction Engine

## Summary

AI Interactive Fiction is a prototype engine for text adventures where LLMs generate the next scene, player choices, memory, and SVG artwork.

## Role

Solo developer:

- interaction model
- prompt and response structure
- frontend UI
- Firebase Functions backend
- OpenAI/Gemini provider integration
- SVG scene rendering and sanitization

## Core Idea

The player starts a story, chooses an action, and the engine generates the next scene. Each response contains:

- title
- description
- SVG scene
- choices
- memory / context for the next step

## Technology

- Vite
- Firebase Hosting
- Firebase Functions
- OpenAI API
- Gemini API
- HTML/CSS/JavaScript
- SVG sanitization in the browser

## Engineering Notes

The important part is not just calling an AI API. The prototype explores how to shape LLM output into a stable game loop:

- structured responses
- persistent story memory
- choice-driven branching
- provider/model selection
- safe SVG rendering
- fallback handling when generated output is invalid

## Status

Prototype / AI-assisted product experiment.

