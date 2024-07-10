## Input / Output

```mermaid
flowchart LR
    A{bot-bot}
    A --> B{bot-keepalive} --> A
    C{bot-feedstocks}
    PRS{bot-prs}
    G{bot-make-graph}
    I{bot-update-status-page}
    MIGRATORS{bot-make-migrators}

    PR_JSON(fa:fa-folder pr_json)
    PR_INFO(fa:fa-folder pr_info)
    NODE_ATTRS(fa:fa-folder node_attrs)
    VERSION_PR_INFO(fa:fa-folder version_pr_info)
    STATUS(fa:fa-folder status)

    FEEDSTOCKS_JSON[fa:fa-file all_feedstocks.json]
    GRAPHS_JSON[fa:fa-file graph.json]
   
    A -- writes --> PR_JSON
    A -- writes --> PR_INFO
    A -- writes --> VERSION_PR_INFO

    FEEDSTOCKS_JSON -- reads--> C --writes--> FEEDSTOCKS_JSON

    FEEDSTOCKS_JSON -- reads--> G
   
    GRAPHS_JSON -- reads --> PRS -- writes --> PR_JSON
    GRAPHS_JSON -- reads --> MIGRATORS
    G -- writes --> GRAPHS_JSON
    

    G -- writes --> PR_INFO
    G -- writes --> VERSION_PR_INFO
    G -- writes --> NODE_ATTRS
    
    I -- writes --> STATUS
    PRS -- triggers --> I
```
```mermaid
flowchart LR
    PYPI{bot-pypi-mapping}
    
    VERSIONS{bot-versions}
    RELOCK{bot-relock}
```

## runtime 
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