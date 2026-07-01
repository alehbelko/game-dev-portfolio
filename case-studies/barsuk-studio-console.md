# Barsuk Studio Console

## Summary

Barsuk Studio Console is an internal operations console for managing and analyzing a mobile game portfolio. It is designed around reporting, connector health, store/publishing workflows, and analytics across the studio's own games.

## Role

Solo developer:

- product planning
- Next.js application structure
- connector health surfaces
- reporting UI
- Google OAuth integration
- API integration planning
- analytics and metrics modeling

## Product Scope

The console is intended to unify operational data from:

- AdMob
- Firebase / GA4
- BigQuery
- Google Play Developer API
- Google Ads API
- App Store / future reporting sources

## Technology

- Next.js
- React
- TypeScript
- Tailwind CSS
- Recharts
- Google OAuth
- JOSE/JWT
- BigQuery
- Google Play `androidpublisher` API

## Engineering Notes

The project models common studio operations:

- connector health
- OAuth token state
- country-level metrics
- revenue/spend/install reporting
- ROAS/CPI/profit calculations
- safe action workflows for future automation

This is an internal tool, not a public SaaS product. It shows backend/API integration work beyond the games themselves.

