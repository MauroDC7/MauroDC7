name: Update profile

on:
  schedule:
    - cron: "17 5 * * *" # every day at 05:17 UTC
  workflow_dispatch:

permissions:
  contents: write

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      # Totals only: no repository names or links end up in the README.
      - name: Update recent activity
        uses: actions/github-script@v8
        with:
          github-token: ${{ secrets.STATS_TOKEN || secrets.GITHUB_TOKEN }}
          script: |
            const fs = require("fs");
            const to = new Date();
            const from = new Date(to.getTime() - 29 * 24 * 60 * 60 * 1000);
            const { user } = await github.graphql(
              `query ($login: String!, $from: DateTime!, $to: DateTime!) {
                user(login: $login) {
                  contributionsCollection(from: $from, to: $to) {
                    contributionCalendar {
                      totalContributions
                      weeks { contributionDays { date contributionCount } }
                    }
                  }
                }
              }`,
              { login: context.repo.owner, from: from.toISOString(), to: to.toISOString() }
            );
            const calendar = user.contributionsCollection.contributionCalendar;
            const active = calendar.weeks
              .flatMap((week) => week.contributionDays)
              .filter((day) => day.contributionCount > 0);
            const plural = (n, word) => `${n} ${word}${n === 1 ? "" : "s"}`;
            let text = "";
            if (active.length > 0) {
              const last = new Date(active[active.length - 1].date).toLocaleDateString("en-GB", {
                day: "numeric", month: "long", year: "numeric", timeZone: "UTC",
              });
              text =
                `**Last 30 days:** ${plural(calendar.totalContributions, "contribution")} ` +
                `on ${plural(active.length, "day")}, most recently on ${last}.\n`;
            }
            const readme = fs.readFileSync("README.md", "utf8");
            const section = /(<!--START:activity-->\n)[\s\S]*?(<!--END:activity-->)/;
            if (!section.test(readme)) throw new Error("Activity markers not found in README.md");
            const body = text ? `\n${text}\n` : "";
            fs.writeFileSync("README.md", readme.replace(section, (_, start, end) => start + body + end));

      - name: Statistics card
        uses: stats-organization/github-readme-stats-action@e867442cca6115477f84d4b8c37dc6f340df6dbe # v2.1.1
        with:
          card: stats
          options: username=${{ github.repository_owner }}&show_icons=true&hide_rank=true&bg_color=ffffff&title_color=1f2328&text_color=59636e&icon_color=0969da&border_color=d1d9e0
          path: profile/stats.svg
          token: ${{ secrets.STATS_TOKEN || secrets.GITHUB_TOKEN }}

      - name: Languages card
        uses: stats-organization/github-readme-stats-action@e867442cca6115477f84d4b8c37dc6f340df6dbe # v2.1.1
        with:
          card: top-langs
          options: username=${{ github.repository_owner }}&layout=compact&langs_count=6&bg_color=ffffff&title_color=1f2328&text_color=59636e&border_color=d1d9e0
          path: profile/top-langs.svg
          token: ${{ secrets.STATS_TOKEN || secrets.GITHUB_TOKEN }}

      - name: Commit changes
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add README.md profile
          git diff --cached --quiet && exit 0
          git commit -m "Update profile"
          git push
