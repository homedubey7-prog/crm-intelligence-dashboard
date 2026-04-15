# CRM Intelligence Dashboard Setup

## Step 1: Connect Your CRM (30 min)
1. Go to zapier.com → Create new Zap
2. Connect Salesforce/HubSpot account
3. Query: All Active customers with ARR
4. Schedule: Daily at 6 AM UTC

## Step 2: Set Up Airtable Base (45 min)
1. Create new Airtable base
2. Create tables:
   - Customer Master Data
   - Customer Health Metrics
   - Calculated Scores
3. Add formulas from config/health_score_formula.json

## Step 3: Build Looker Studio Dashboard (45 min)
1. Connect Airtable as data source
2. Create overview cards
3. Add health score distribution chart
4. Create at-risk customer table
5. Set data refresh: Daily

## Health Score Formula

Health Score = (NPS × 30%) + (Usage × 25%) + (Features × 20%) + (Payment × 15%) + (Activity × 10%)

See config/health_score_formula.json for thresholds.
