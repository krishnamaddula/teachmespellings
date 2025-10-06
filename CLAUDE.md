# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A lightweight, mobile-first web app for learning word spellings and pronunciations. Designed specifically for iPhone Safari with no build dependencies.

## Development Setup

This is a static HTML app with no build process. To run:
- Open `index.html` directly in a browser, or
- Use any static file server: `python3 -m http.server 8000`

## Architecture

Single-page application built with vanilla HTML/CSS/JavaScript:
- `index.html`: Complete application (markup, styles, and logic in one file)
- Uses Web Speech API for both voice input (speech recognition) and text-to-speech pronunciation
- Integrates with Free Dictionary API (dictionaryapi.dev) for phonetic pronunciation data
- Mobile-optimized with touch-friendly controls and responsive design
- Kid-friendly interface with large microphone button for voice input
