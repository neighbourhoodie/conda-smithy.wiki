```mermaid
classDiagram
class bot-bot {
    setup
    run migrations: conda-forge-tick auto-tick
    git status
    deploy
    trigger bot-bot()
}
bot-keepalive ..* bot-bot
bot-keepalive : runs 1*/hour
bot-keepalive : conditionally triggers the bot-bot()

bot-feedstocks : runs 1*/hour
bot-feedstocks : conda-forge-tick gather-all-feedstocks()

bot-make-graph : runs every 15 min
bot-make-graph : update-nodes() conda-forge-tick make-graph --job=${BOT_JOB} --n-jobs=3
bot-make-graph : make-graph() conda-forge-tick make-graph --update-nodes-and-edges && retriggers workflow


class bot-prs {
    runs every 15 min
    prs: conda-forge-tick update-prs --n-jobs=4()
    prs-trigger: retriggers prs & trigger update-status-page()
}

bot-prs --> update-status-page
update-status-page: conda-forge-tick make-status-report
```