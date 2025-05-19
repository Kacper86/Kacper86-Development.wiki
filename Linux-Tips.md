### ls - Sort by Latest Changes at the Top
`ls -lht`

More info: [ls command](https://futurestud.io/tutorials/ubuntu-debian-sort-ls-by-last-changed-date#:~:text=Shutdown%20a%20Machine-,Sort%20Files%20in%20ls%20by%20Date,the%20recently%20changed%20files%20first.)

### What application is using selected port?

The best tool for that would be:

`lsof -i :51005`

As netstat will often not find what is using the port...

### Download file via SSH in GitBash

pscp support-dev@ap-riskmart5d:/data01/logs/ripl/5d/ap-mars-server/* .