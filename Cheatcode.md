## Merge files into one as .txt or any other extension

`Get-ChildItem -Recurse -File -Path . -Include *.svelte,*.css,*.scss,*.ts,*.md |`
`ForEach-Object {`
    `"==== $($_.FullName) ===="`
    `Get-Content $_`
`} | Out-File combined.txt`
