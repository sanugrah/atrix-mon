name: Update clefr.id Daily Seed

on:
  schedule:
    # 02:30 UTC = 09:30 WIB (sesi pagi IDX) & 10:15 UTC = 17:15 WIB (penutupan IDX)
    - cron: '30 2 * * 1-5'
    - cron: '15 10 * * 1-5'
  workflow_dispatch:

permissions:
  contents: write

jobs:
  build-seed:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Fetch regional FX & normalize daily-seed.json
        env:
          TWELVEDATA_API_KEY: ${{ secrets.TWELVEDATA_API_KEY }}
        run: node scripts/build-daily-seed.mjs

      - name: Commit updated daily-seed.json
        run: |
          git config user.name "clefr-bot"
          git config user.email "bot@clefr.id"
          git add daily-seed.json
          if git diff --staged --quiet; then
            echo "No changes in daily-seed.json"
          else
            git commit -m "chore: update daily-seed.json ($(date -u +%Y-%m-%dT%H:%MZ))"
            git push
          fi