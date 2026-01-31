# Wine Tasting Mood Tracker

A simple web app for tracking mood ratings at wine tasting events.

## Features

- **Mood Voting**: Track Bad, Ok, and Good reactions for each wine
- **Average Score**: Calculates score on a 1-10 scale with visual mood indicator
- **Boozeability Index**: Rate each wine's drinkability on a 4-level scale
- **Wine Management**: Add, edit, and delete wines
- **Persistent Storage**: Data saved to browser localStorage

## Scoring

| Mood | Score |
|------|-------|
| Bad  | 1     |
| Ok   | 5     |
| Good | 10    |

## Boozeability Levels

| Level | Name | Description |
|-------|------|-------------|
| 1 | Low | Difficult to drink in quantity. Strong, heavy, or tiring. |
| 2 | Moderate | Drinkable in small amounts, but self-limiting. |
| 3 | High | Easy to drink and pleasantly balanced. Alcohol is subtle. |
| 4 | Extreme | Effortlessly drinkable. Actively encourages overconsumption. |

## Running

### Local
Open `index.html` in a browser of your choice.

### Docker
Nginx:alpine image with a portmap to :8080
```bash
docker compose up -d
```
Access at `http://localhost:8080`

To rebuild after changes:
```bash
docker compose up -d --build
```
