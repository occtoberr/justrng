# RNG Vault

RNG Vault is a random-number simulator inspired by random-number games. It features number rolling, rarity tiers, EP progression, collectible badges, milestones, and discovery history.

**Website:** https://occtoberr.github.io/justrng/

## Project Status

RNG Vault is no longer actively developed or maintained.

Account creation is currently broken and does not work. Cloud accounts and cross-device synchronization should therefore be considered unavailable.

The project is still available to use in Guest Mode, with progress saved locally in the browser.

## Features

- Random numbers from 0 to 1,000,000
- Custom minimum and maximum ranges
- Rarity system
- 100+ collectible badges
- Rare exact-number badges
- EP system and milestones
- Total rolls and best EP tracking
- Best number tracking
- Anomaly and Mythic counters
- Clickable Anomaly and Mythic history
- Recent roll history
- Auto Roll
- Spacebar rolling
- Mythic sound effects and visual effects
- Three-second Mythic pause
- Local browser saving
- Responsive dark interface

## Collection System

RNG Vault focuses on long-term progression and collecting.

Badges range from common discoveries to extremely rare number-specific achievements. Completing the entire collection is intended to be a long-term challenge.

## Saving and Accounts

Guest Mode uses browser localStorage to save progress locally.

The project also includes an optional Supabase integration intended to provide:

- Email and password authentication
- Cloud saves
- Cross-device synchronization

However, account creation is currently broken, so these online features are not functional.

## Security

The browser uses the Supabase project URL and public/publishable key.

Supabase secret and service-role keys must never be exposed in client-side code.

The database is configured to use Row Level Security (RLS).

## AI Disclosure

This project was created and refined with assistance from AI.

AI assistance was used for:

- HTML structure
- CSS styling
- JavaScript logic
- Badge-system ideas
- User interface features
- Cloud-save integration
- Debugging
- Documentation

The project was developed with assistance from OpenAI ChatGPT.

## Inspiration and Credits

RNG Vault is an original project and is not affiliated with RNGdle.

RNGdle inspired the general concept of random-number rarity, badges, and EP-based progression.

Sources consulted during development included:

- RNGdle official About page
- CubityFirst/rngdle-ep-calculator
- Supabase official documentation
- GitHub Pages official documentation

RNG Vault does not use RNGdle's proprietary source code, backend, account system, or daily-roll mechanism.

## Disclaimer

RNG Vault is a standalone simulator.

It does not automate RNGdle, bypass its daily limits, interact with its backend, or modify the original game.

All number rolling takes place locally in the browser.

## Version

**RNG Vault v3.0.0**

## Technology

- HTML
- CSS
- JavaScript
- Browser localStorage
- Web Audio API
- Supabase
- GitHub Pages

## License

This project can be used and modified for personal projects.

If you redistribute a modified version, keeping the original project attribution and AI disclosure is appreciated.
